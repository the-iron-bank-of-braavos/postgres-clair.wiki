Welcome to the postgres-clair wiki!

```yaml
introspection_addr: 0.0.0.0:8089
http_listen_addr: 0.0.0.0:6060
log_level: info
indexer:
  connstring: host=localhost port=5432 user=clair password=clair dbname=clair sslmode=disable
  scanlock_retry: 10
  layer_scan_concurrency: 5
  migrations: true
matcher:
  indexer_addr: "localhost:8080"
  connstring: host=localhost port=5432 user=clair password=clair dbname=clair sslmode=disable
  max_conn_pool: 100
  run: ""
  migrations: true
updaters:
  sets:
    - "SET_UPDATER"
matchers:
  disable_updaters: false
  config:
    crda:
      url: https://f8a-analytics-preview-2445582058137.production.gw.apicast.io/?user_key=3e42fa66f65124e6b1266a23431e3d08
      
notifier:
  indexer_addr: http://clair-indexer:8080/
  matcher_addr: http://clair-matcher:8080/
  connstring: host=localhost port=5432 user=clair password=clair dbname=clair sslmode=disable
  migrations: true
  delivery_interval: 1m
  poll_interval: 5m
```

```yaml
name: "Clair Scan"
description: "Image Vulnerability Scan"

inputs:
  image:
    description: 'Container image to scan'
    required: true
  local:
    description: 'It tells if the container image is deployed localy or remote. Values: yes | no'
    required: false
    default: 'yes'
  report_format:
    description: 'Report format. Values: xml | json | text'
    required: false
    default: 'json'
  report_path:
    description: 'Path to save the report'
    required: true
  clair_timeout:
    description: 'Establish the timeout in seconds while waiting for Clair to be ready, useful for slower runners'
    required: false
    default: 120
  updater:
    description: 'Set Updater E.G. debian'
    required: true
    
runs:
  using: "composite"
  steps:
    - run: |
        sed -i 's/SET_UPDATER/${{ inputs.updater }}/g' $GITHUB_ACTION_PATH/config.yaml
        chmod +x $GITHUB_ACTION_PATH/run.sh && $GITHUB_ACTION_PATH/run.sh ${{inputs.clair_timeout}}
        if [[ "${{ inputs.local }}" != "yes" ]]; then \
          docker pull ${{ inputs.image }}
        fi
        docker tag ${{ inputs.image }} localhost:5000/${{ inputs.image }} && docker push localhost:5000/${{ inputs.image }}
        docker exec clair clairctl -D report -o ${{ inputs.report_format }} localhost:5000/${{ inputs.image }} > ${{ inputs.report_path }}
      shell: bash
```

```yaml
version: '3'

services:
  postgres:
    container_name: postgres
    environment:
      - POSTGRES_PASSWORD=clair
      - POSTGRES_USER=clair
      - POSTGRES_DB=clair
    #postgres:9.6.23
    image: postgres@sha256:0c544a9de02082855b4ee592d59685403a8b51acdcd559cef4140ad9ef1396bd
    network_mode: host
    restart: always
    volumes:
      - postgres-volume:/var/lib/postgresql/data:rw 
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U clair -d clair"]
      interval: 10s
      timeout: 9s
      retries: 3

  clair:
    container_name: clair
    depends_on:
      - postgres
    #clair:4.2.0
    image: quay.io/projectquay/clair@sha256:917df97fd182bf45d880649285b45e730a52e6cca4b70e3b0a810d4e39d43c9a
    network_mode: host 
    restart: always
    volumes:
      - ./reports:/reports:rw
      - ./config.yaml:/config/config.yaml:ro
      - /tmp:/tmp

  registry:
    container_name: registry
    #registry: 2.7.1
    image: registry@sha256:42043edfae481178f07aa077fa872fcc242e276d302f4ac2026d9d2eb65b955f
    network_mode: host
    volumes:
      - registry-volume:/var/lib/registry:rw
    
volumes:
  postgres-volume:
  registry-volume:
```

```bash
#!/bin/bash
# params:
#        $1: clair readiness timeout in senconds

docker-compose -f $GITHUB_ACTION_PATH/docker-compose.yml up -d registry postgres

timetorun=30
stoptime=$((timetorun + $(date +%s)))

function checkClairStatus() {
    DONE=$(docker logs -n 1000 clair 2>&1 | jq 'select(.message=="starting background updates")' -)

    if [ -z "$DONE" ]; then
	return 0;
    else
        return 1;
    fi
}

echo "Checking postgres status..."
while [ true ]
do 
    if [[ $(date +%s) > $stoptime ]]; then
        echo "[Error]: Timeout waiting for Postgres"
        docker logs -n 1000 postgres
        exit 1;
    fi
    
    docker exec postgres psql -U clair -d clair &> /dev/null 2>&1
    
    if [[ "$?" -eq 0 ]]; then
        echo "Postgres is ready!"
        docker-compose -f $GITHUB_ACTION_PATH/docker-compose.yml up -d clair
        break;
    fi
    
    sleep 1;
done

timetorun=$1
stoptime=$((timetorun + $(date +%s)))

echo "Checking clair status..."
while [ true ]
do  
    if [[ $(date +%s) > $stoptime ]]; then
        echo "[Error]: Timeout waiting for Clair"
        docker logs -n 1000 clair
        exit 1;
    fi

    checkClairStatus
    STATUS=$?
    
    curl --max-time 5 http://localhost:6060 &> /dev/null 2>&1
    
    if [[ "$?" -eq 0 && $STATUS -eq 1 ]]; then
        echo "Clair is ready!"
        break;
    fi
    
    sleep 5;
    echo "Waiting for Clair to be ready..."
done
```
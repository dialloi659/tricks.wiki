```bash
#!/bin/bash

# Ensure a prefix argument is provided
if [ -z "$1" ]; then
    echo "Error: Please provide a name prefix."
    echo "Usage: $0 <prefix>"
    exit 1
fi

PREFIX="$1"

echo "=== Previewing targets starting with '$PREFIX' ==="
echo ""

echo "[Containers to stop and remove]:"
docker ps -a --filter "name=^${PREFIX}" --format "table {{.ID}}\t{{.Names}}\t{{.Status}}"
echo ""

echo "[Volumes to remove]:"
docker volume ls --filter "name=^${PREFIX}" --format "table {{.Name}}"
echo ""

# Ask for user confirmation
read -p "Are you sure you want to delete these containers and volumes? (y/N): " CONFIRM

if [[ "$CONFIRM" =~ ^[Yy]$ ]]; then
    echo ""
    echo "Stopping containers..."
    docker ps -a --filter "name=^${PREFIX}" -q | xargs -r docker stop

    echo "Removing containers..."
    docker ps -a --filter "name=^${PREFIX}" -q | xargs -r docker rm

    echo "Removing volumes..."
    docker volume ls --filter "name=^${PREFIX}" -q | xargs -r docker volume rm

    echo "Done!"
else
    echo "Operation cancelled. No changes were made."
    exit 0
fi
```
# Hosting
The TEST environment runs on a self-hosted machine running [Portainer](https://docs.portainer.io/start/architecture).
- The machine runs two Docker Stacks:
    1. focusapi
    2. porkbun-ddns
- The machine hosts a volume for the API database to have persistant storage between deployments
    1. focusapidb_data

### FocusApi
The FocusApi stack uses the `docker-compose.yml` file in the `FocusFriends` repo's base folder to construct a stack of containers.
The containers are:
1. A FocusApi application instance
2. A SQL Server instance



### Porkbun-ddns
A service that periodically updates the TEST environment domain's DNS records to register the correct address for routing to the hosted environment.
- [Learn more about the program used to achieve this here](https://github.com/mietzen/porkbun-ddns)

The linked repo's `docker-compose.yml` file was used to create a Stack on the TEST Portainer server.

# Continuous Deployment Flow
#### When a commit is pushed to the test branch
1. A new package will be pushed to the [`focusfriends/focusapi:test`](https://github.com/ChrispyPeaches/FocusFriends/pkgs/container/focusfriends%2Ffocusapi) Github Container Registry
    - Learn more about [Github Container Registries](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#about-the-container-registry)
2. A Github webhook will trigger a redeployment to the TEST environment
    - Learn more about [Github Webhooks here](https://docs.github.com/en/webhooks/about-webhooks)
3. When a redeployment is triggered, the FocusApi stack will download and deploy the latest `focusfriends/focusapi:test` package
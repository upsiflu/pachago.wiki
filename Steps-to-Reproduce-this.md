#### github

- Create new Repo with Readme and Wiki on Github

#### nhost

- Log in to nhost and pause or delete your current project if you have the free plan which allows at most 1 project
- Create a new project and connect the new git repo. If the repo doesn't show up, give nhost permission to connect with it.

#### IDE

```shell
sudo curl -L https://raw.githubusercontent.com/nhost/cli/main/get.sh | bash
nhost config pull
```

- Select Github auth method -> xdg-open not available in remote container (github codespace)
- Select PAT method, create PAT in nhost user profile, enter PAT
- If you enter wrong PAT, you are stuck. No way to re-enter it. In that case, `nhost login` and then repeat `nhost config pull`

The config and .secrets are written. The secrets are excluded from git.

- `$ npm install --save-dev @dillonkearns/elm-graphql`

#### Create Backend

https://hasura.io/learn/graphql/hasura/introduction/

https://hasura.io/docs/latest/hasura-cli/quickstart/

`curl -L https://github.com/hasura/graphql-engine/raw/stable/cli/get.sh | bash`

`hasura init .`

`hasura console`

-> ERRO: connectomg tp graphql-engine server failes

possible reasons:(1) wrong root endpoint (2) endpoint must be hasura, not graphql api (3) server not running (4) admin secret incorrect or not set

Ignoring all that stuff for now, we'll go with the online version of hasura and not bother with making a local docker container of it.

https://hasura.io/learn/graphql/elm-graphql/introduction/



#### Create Frontend


- `$ npm install --save-dev @dillonkearns/elm-graphql`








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




## Quitting here. I found that appwriter has significant benefits over nhost and we should switch:

- far more generous, especially if we are acceptes as an Open Source Project
- Significantly nicer Admin panel and Database editor
- It's not as graphQL-centered as nhost, but it does have a graphQL API and that's all we need. Perhaps a future iteration of the app will use its document-based syntax to access the data.
- More future-proof than nhost. More capital, plus it doesn't want to Silo
- Reduced complexity


For posterity, here is the precious content of README:

------

### Backend

1. Install the nhost CLI

```shell
sudo curl -L https://raw.githubusercontent.com/nhost/cli/main/get.sh | bash
nhost config pull
```

- Select the Github auth method. 

> [!NOTE]
> If you are in a remote container (github codespace) without xdg-open, select the PAT method. Create your PAT in your nhost user profile and copy it into the terminal. If you entered wrong PAT, type `nhost login` and then repeat `nhost config pull`.

- Follow the instructions in your terminal.

The config and .secrets are written. The secrets are excluded from git.

> [!TIP]
> - [optional] Now you can launch a local nhost instance on your development computer with `nhost up`. This is safer than connecting with the production backend because you can't break things. Unfortunately this doesn't work in a remote container because it tries to write files outside the repository.

2. Install the Hasura CLI

```shell
curl -L https://github.com/hasura/graphql-engine/raw/stable/cli/get.sh | bash
```

3. Start Hasura

```shell
hasura console
```
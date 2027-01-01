# Video 1: How We Update a Shop Page by Hand

We change one line on a shop page and bring it to two shops, staging and production, in six steps. Then we make a mistake on purpose and repair it.

The commands are for a Mac. We ran them with Docker Desktop, kind and Kubernetes 1.37.0 on 1 January 2027. Your output can look a little different: times, long IDs and the names of the Pods are never the same.

Run one command at a time and read the answer before you go on. If a command fails, stop and repair the problem first. Only the failed check with tag 12 is on purpose.

## What you need

| Tool | What it does | Install |
|---|---|---|
| Docker Desktop | builds images and runs containers | https://docs.docker.com/get-started/get-docker/ |
| kind | makes a small practice cluster on this computer | https://kind.sigs.k8s.io/docs/user/quick-start/ |
| kubectl | sends requests to the cluster | https://kubernetes.io/docs/tasks/tools/ |

Start Docker Desktop and wait until it is running. To open a terminal, press Command + Space, type Terminal and press Return. The first line below says that we use Docker Desktop, also if another Docker program is installed. Then we check the three tools:

```sh
export DOCKER_CONTEXT=desktop-linux
docker version
kind version
kubectl version --client
```

The `export` line normally prints nothing. The next three commands should each show a version. `docker version` must also show a part with the name "Server".

## The files

1. On the main page of this repository on GitHub, click Code, then Download ZIP. Open the downloaded ZIP file.
2. Make the folder for our work:

```sh
mkdir -p ~/practice/cicd
open ~/practice/cicd
```

3. A Finder window opens. Is there already something in it? Then stop, and do not replace your own files. If it is empty, copy everything inside `video-01/start` into it, also the two folders `staging` and `production`.

The sign `~` means your home folder.

| File | What it is |
|---|---|
| `index.html` | the page file: the text of the shop page |
| `Dockerfile` | says how the image is made: a web server and our page |
| `check.sh` | the test: is the heading "My shop" in the page? |
| `staging/deployment.yaml` | settings file of the staging shop: which image runs, and how many copies |
| `staging/service.yaml` | gives the staging shop one address inside the cluster |
| `production/...` | the same two files for the production shop |

Then go to the folder and look:

```sh
cd ~/practice/cicd
ls
```

You should see `Dockerfile`, `check.sh`, `index.html`, `production` and `staging`.

## Before the video starts

This makes the practice cluster and starts both shops with the image `shop:10`.

`KUBECONFIG` tells kind and kubectl which file holds the access to the cluster. We use a file of its own for practice, and not the one that you may have for your work. Keep this file private. First we look whether it already exists:

```sh
ls -l "$HOME/practice/kubeconfig"
```

`No such file or directory` is the right answer here. If the file exists, choose another name that is free, for example `kubeconfig-cicd`, and use it in every `export KUBECONFIG` line.

```sh
export KUBECONFIG="$HOME/practice/kubeconfig"
kind get clusters
```

Is there already a cluster with the name `practice`? It may be from our Kubernetes series. Do not delete it if you still need it. Choose another name for this series, for example `practice-cicd`, and use it in every command that has `--name practice`, also in the later videos.

```sh
kind create cluster --name practice
kubectl config current-context
```

The last answer must be `kind-practice` (or `kind-` and the name that you chose). If it is something else, stop here.

**In every new terminal window**, type these lines first, and check the answer again:

```sh
export DOCKER_CONTEXT=desktop-linux
export KUBECONFIG="$HOME/practice/kubeconfig"
cd ~/practice/cicd
kubectl config current-context
```

Now we start the two shops.

```sh
kubectl create namespace staging
kubectl create namespace production
docker build -t shop:10 .
kind load docker-image shop:10 --name practice
kubectl apply -f staging/
kubectl apply -f production/
kubectl rollout status deployment/shop -n staging
kubectl rollout status deployment/shop -n production
```

The last two commands end with `deployment "shop" successfully rolled out`.

What the commands do:

| Command | Meaning |
|---|---|
| `kubectl create namespace` | makes a separate area in the cluster, one for each shop |
| `docker build -t shop:10 .` | builds an image with the name `shop` and the tag `10`; the dot means "from this folder" |
| `kind load docker-image` | copies the image from this computer into the practice cluster |
| `kubectl apply -f` | sends a settings file, or a folder with settings files, to the cluster |
| `kubectl rollout status` | waits until the update is finished |
| `-n staging` | "in the area staging" |

## How we open a shop

In the video we only say "we open the shop". These are the commands. Each one keeps running, and while it runs you can see the page in the browser.

| Shop | Command | Address in the browser |
|---|---|---|
| staging | `kubectl port-forward service/shop 8081:80 -n staging` | http://localhost:8081 |
| production | `kubectl port-forward service/shop 8080:80 -n production` | http://localhost:8080 |

When you have seen the page, press Control + C in the terminal to stop the command.

**After every update, stop the command and start it again.** It stays connected to one running copy of the shop, and an update replaces the copies. `localhost` means this computer. If the browser still shows the old page, reload it.

## The editor nano

`nano index.html` opens a file in the terminal. Move with the arrow keys. To save, press Control + O and then Return. To close, press Control + X.

## The first change: tag 11

Open both shops. Both say "Open Monday to Friday". Then look at what runs now. In the column IMAGES, both answers should show `shop:10`.

```sh
kubectl get deployments -n production -o wide
kubectl get deployments -n staging -o wide
```

**1 Change.** Open the page file, and change `Open Monday to Friday` to `Open every day`.

```sh
nano index.html
```

Read the saved file with `cat index.html`. Then open both shops again. They still say "Open Monday to Friday": we changed only the file on this computer.

**2 Check.**

```sh
sh check.sh
```

Should appear: `CHECK PASSED`

**3 Build.** We give every new image a new tag.

```sh
docker build -t shop:11 .
```

**4 Copy.**

```sh
kind load docker-image shop:11 --name practice
```

**5 Staging.** Change `image: shop:10` to `image: shop:11` in the settings file of the staging shop. Then send the file to the cluster, and wait for the update.

```sh
nano staging/deployment.yaml
kubectl apply -f staging/deployment.yaml
kubectl rollout status deployment/shop -n staging
```

Open the staging shop. It says "Open every day". The production shop still says "Open Monday to Friday".

**6 Production.** The same line in the other settings file, with the same tag. We don't build again.

```sh
nano production/deployment.yaml
kubectl apply -f production/deployment.yaml
kubectl rollout status deployment/shop -n production
```

Open the production shop. Now it says "Open every day" too.

## The second change, with a mistake: tag 12

Open the page file again. Add a new last line, `<p>Free delivery this week</p>`. And on purpose, delete the `p` of "shop" in the heading, so that it says `<h1>My sho</h1>`.

```sh
nano index.html
```

We skip the check, as in the video. When nano opens the settings file, change `image: shop:11` to `image: shop:12`.

```sh
docker build -t shop:12 .
kind load docker-image shop:12 --name practice
nano staging/deployment.yaml
kubectl apply -f staging/deployment.yaml
kubectl rollout status deployment/shop -n staging
kubectl get pods -n staging
```

A Pod is one running copy of the shop. The new ones show `1/1` under READY. For a short time you may also see an old one with `Terminating`.

Open the staging shop. The heading is wrong, although the cluster says ready. The cluster only asks whether the page responds. It does not read the words.

We do not change the production shop. Open it: its heading still says "My shop". Now we run the test that we skipped:

```sh
sh check.sh
```

Should appear: `CHECK FAILED: the heading My shop is missing`

## The repair: tag 13

Put the `p` back, so that the heading is `<h1>My shop</h1>` again. Then we run the check.

```sh
nano index.html
sh check.sh
```

Continue only if the answer is `CHECK PASSED`. In the settings file of the staging shop, change `shop:12` to `shop:13`.

```sh
docker build -t shop:13 .
kind load docker-image shop:13 --name practice
nano staging/deployment.yaml
kubectl apply -f staging/deployment.yaml
kubectl rollout status deployment/shop -n staging
```

Open the staging shop and look at the heading and the new line. If both are right, continue. In the settings file of the production shop, change `shop:11` to `shop:13`.

```sh
nano production/deployment.yaml
kubectl apply -f production/deployment.yaml
kubectl rollout status deployment/shop -n production
```

At the end, both shops show "My shop", "Open every day" and "Free delivery this week".

The folder [`pages`](pages) has the page file after each step (`index-10.html` to `index-13.html`), if you want to compare.

## When something goes wrong

| What you see | What to do |
|---|---|
| `Cannot connect to the Docker daemon` | Start Docker Desktop and wait until it is running. |
| `The connection to the server ... was refused`, or the context is wrong | Start Docker Desktop. Type the lines from "In every new terminal window" again, with the names that you chose. Continue only if the context is `kind-` and the name of your cluster. |
| `rollout status` waits and does not end | Press Control + C. Run `kubectl get pods -n staging` (or `-n production`). `ErrImagePull` or `ImagePullBackOff` means that the cluster could not get the image. Compare the tag in the settings file with the tag in `docker build` and `kind load`, and run `kind load` again. |
| The page is still the old one | Stop the port forward with Control + C, start it again and reload the page. |
| `address already in use` | Another program uses the port. Stop an older port forward, or use another number before the colon, for example `8090:80`, and open http://localhost:8090. |
| `no such file or directory` | Run `cd ~/practice/cicd`. |

## Keep it or remove it

Keep the cluster and the folder `practice/cicd` for videos 4, 7 and 8. You can close Docker Desktop and continue another day.

If you want to remove the cluster, this command deletes it and both shops. Be sure that the name is the one that you made for this series. The files in `practice/cicd` stay.

```sh
kind delete cluster --name practice
```

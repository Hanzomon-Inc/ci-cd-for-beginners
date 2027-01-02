# Video 4: Build and Push a Docker Image with GitHub Actions

We add a second job to our workflow. When new commits reach the main branch and the test passes, it builds the image of our shop on a computer at GitHub and stores it in a registry, the GitHub Container Registry. Then we download the image, and start the shop from it.

You do not have to type along. Watching is enough.

The commands are for a Mac. We ran them on 2 January 2027. Your output can look a little different: times, the short numbers of the commits, the number of the run and the name of your account are never the same as ours.

Run one command at a time and read the answer before you go on. If a command fails, stop and repair the problem first. Only the first, refused download is on purpose.

## Names in this guide

| Name | Meaning |
|---|---|
| `OWNER` | the name of your own GitHub account, **in small letters**. An image name may not contain capital letters. If your account is `Sam-Example`, write `sam-example`. |
| `N` | the number of the run that built the image. In the video it is 7, so the tag is `1.0.7`. |
| `shop-practice` | the name of the repository, and also the name of the package that GitHub makes for the image |

In the video, the owner is our organization, so the full name of the image there is `ghcr.io/hanzomon-inc/shop-practice:1.0.7`.

## What you need

- Everything from the guides of [video 2](../video-02/README.md) and [video 3](../video-03/README.md): the folder `~/practice/shop` and the repository `shop-practice` on GitHub, as at the end of video 3, with all pull requests merged.
- Docker Desktop, only for the last part, "Download the image" and "Start the shop". Install: https://docs.docker.com/get-started/get-docker/ . The build itself runs at GitHub, not on your computer. You need no cluster.
- Windows: Git Bash, and Docker Desktop set to Linux containers.

**Check the package name first.** Open the page of your account on GitHub and click "Packages". Is there already a package with the name `shop-practice`? Then choose another name that is free, for example `shop-practice-2`. Use it everywhere below where this guide says `shop-practice` for the package: in the line `tags:` of the workflow, in every `docker` command, on the package page, in the field where GitHub asks for the name, and in the staging part. Never make a package public for this exercise that existed before.

**Use your own personal account.** If the repository belongs to an organization, for example at your work, stop, and do the exercise in your own account.

If you chose another folder than `~/practice/shop` in video 2, use that folder here too.

## The branch

We start from the main branch, up to date:

```sh
cd ~/practice/shop
git switch main
git pull --ff-only
```

Should appear: `Already on 'main'` (or `Switched to branch 'main'`), then `Already up to date.`

If `git pull` brings new commits instead, that is fine: you had not pulled after the last merge of video 3.

```sh
git switch -c image-job
```

Should appear: `Switched to a new branch 'image-job'`

## The workflow file

First look at the file that you have now:

```sh
cat .github/workflows/ci.yml
```

It should be the file of video 3, with 15 lines and one job, `test`. If you have changed this file yourself since video 3, keep a copy of your changes before you go on.

Now open it:

```sh
nano .github/workflows/ci.yml
```

Replace the whole text. In nano, Control + K removes one line: press it until the file is empty. Then paste the text below. Change `OWNER` in the line `tags:` to your account name in small letters. Save with Control + O and Return, and close with Control + X. The same text is in the file [`ci.yml`](ci.yml) beside this guide.

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - run: sh check.sh

  image:
    needs: test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
      - uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ghcr.io/OWNER/shop-practice:1.0.${{ github.run_number }}
          labels: org.opencontainers.image.revision=${{ github.sha }}
```

**One difference to the video.** The video shows the short form of the four ready-made programs (`@v7`, `@v4`). The file here names the exact commit of each program instead, with the version behind the sign `#`; on 2 January 2027 the short and the long form led to the same commit, and video 6 explains the long codes.

Read the file once more, and look for your account name in the line `tags:`.

```sh
cat .github/workflows/ci.yml
```

Then ask Git how much has changed:

```sh
git diff --stat
```

Should appear:

```
 .github/workflows/ci.yml | 23 +++++++++++++++++++++++
 1 file changed, 23 insertions(+)
```

If your file from video 3 had the short form `@v7`, Git counts 24 insertions and 1 deletion here. That is also right.

You do not have to write `GITHUB_TOKEN` anywhere else, and you never see its value. GitHub makes this token new for each job, and it ends with the job.

### What the new lines do

| Line | Meaning |
|---|---|
| `image:` | the name of the second job |
| `needs: test` | wait for the test job; if the test fails, this job does not run |
| `if: github.event_name == 'push'` | run only for a push. Together with `branches: [main]` at the top, this means a push to the main branch. A merge is such a push. For a pull request, the job is skipped |
| `runs-on: ubuntu-latest` | on a runner, a computer at GitHub |
| `permissions:` inside the job | what the token of this job may do. `packages: write` means that the job may add a package, not only read it. `contents: read` must be written again here: when we set permissions for one job, we must list everything that it needs. This job reads our files and stores the image |
| `docker/login-action` with `registry`, `username`, `password` | signs in to the registry `ghcr.io` with the token of the job |
| `docker/setup-buildx-action` | prepares the build program |
| `docker/build-push-action` | builds the image and sends it to the registry |
| `context: .` | build from the folder of the repository |
| `platforms:` | build for two kinds of computers (see "Side facts") |
| `push: true` | send the image to the registry. For images, "push" means send and "pull" means download |
| `tags:` | the full name of the image: the registry, the owner, the package, and after the colon the tag |
| `${{ github.run_number }}` | the number of the run. GitHub counts it |
| `labels:` | stores the number of the commit inside the image |

## The file `.dockerignore`

The `Dockerfile` stays as it is. We add one small file beside it. With it, the page file is the only one of our shop files that the build can copy into the image. Files that start with a dot are hidden, so first we look whether it already exists:

```sh
ls -a
```

You should see `.`, `..`, `.git`, `.github`, `Dockerfile`, `README.md`, `check.sh` and `index.html`, and no `.dockerignore`. If there is one already, read it with `cat .dockerignore` and do not replace it without looking.

```sh
nano .dockerignore
```

Type or paste these three lines, save and close. The same text is in the file [`dockerignore.txt`](dockerignore.txt) beside this guide.

```
# Only the page goes into the build.
*
!index.html
```

The star means "leave out everything". The line with the exclamation mark means "but not the page file".

```sh
cat .dockerignore
```

## Commit, pull request, merge

```sh
git add .github/workflows/ci.yml .dockerignore
git commit -m "Add the image job"
```

Should appear:

```
[image-job 3b9d419] Add the image job
 2 files changed, 26 insertions(+)
 create mode 100644 .dockerignore
```

If your file from video 3 had the short form `@v7`, Git counts 27 insertions and 1 deletion. That is also right.

```sh
git push -u origin image-job
```

Should appear, among other lines:

```
remote:      https://github.com/OWNER/shop-practice/pull/new/image-job
 * [new branch]      image-job -> image-job
branch 'image-job' set up to track 'origin/image-job'.
```

On GitHub:

1. In the yellow box, click "Compare & pull request", then "Create pull request". The title is `Add the image job`.
2. Look at the lower part of the pull request. After some seconds you should see "All checks have passed", and two lines: `ci / test (pull_request)` with a green tick, and `ci / image (pull_request)` with a grey circle with a line through it and the word "Skipped". The image job did not run, because this is a pull request and not a push to the main branch.
3. Click "Actions", then the run "Add the image job" at the top. The box `test` has a green tick. The box `image` has the grey circle with a line through it, and `0s`. Go back to the pull request.
4. Click "Merge pull request" (with "Create a merge commit", as in video 2), then "Confirm merge".
5. Under the repository name, click "Actions". A new run is on top, with a name that starts with "Merge pull request" and the branch `main`. Remember the number after `ci #`. That is `N`. In the video it is `ci #7`.
6. Click the run. It now has two boxes, `test` and `image`. Wait until both have a green tick. In our recording, the image job took 41 seconds.
7. Click `image`. The list shows the sign in (a line that starts with "Run docker/login-action"), then the preparation (starts with "Run docker/setup-buildx-action"), then the build and the sending in one line (starts with "Run docker/build-push-action").

Then, on the laptop:

```sh
git switch main
git pull --ff-only
```

Should appear at the end:

```
Fast-forward
 .dockerignore            |  3 +++
 .github/workflows/ci.yml | 23 +++++++++++++++++++++++
 2 files changed, 26 insertions(+)
 create mode 100644 .dockerignore
```

**If the image job fails:**

| What the log says | What to do |
|---|---|
| `repository name must be lowercase` | `OWNER` in the line `tags:` has a capital letter. Repair it in a new branch and a new pull request. |
| an error about permission, or `denied` | Check that `packages: write` is inside the image job, and that `OWNER` is your own account. If a package with this name already exists in the account and belongs to another repository, the job is refused too: choose a name that is free (see "What you need"). |

## Where the image is

1. Open the main page of the repository. On the right side, under "Packages", click `shop-practice`.
2. The package page shows the name with the tag, `shop-practice 1.0.N`, and beside it the word "Private".
3. Under "Install from the command line", GitHub shows the complete command to download the image. Copy it from there. Then `OWNER` and `N` are surely right.

A package is private when it is new. That is true also when the repository is public.

## Download the image

Start Docker Desktop and wait until it is running. As in video 1, the first line below says that we use Docker Desktop on this computer, also if another Docker is set up. Type it in every new terminal window before a `docker` command.

```sh
export DOCKER_CONTEXT=desktop-linux
docker version
```

The first line prints nothing. The answer of the second must show a part with the name "Server".

Now the download, with your own `OWNER` and `N`:

```sh
docker pull ghcr.io/OWNER/shop-practice:1.0.N
```

Should appear, on purpose:

```
Error response from daemon: error from registry: unauthorized
unauthorized
```

The registry refuses us. The package is private, and Docker on the laptop is not signed in to the registry.

If the download works at once, Docker on your laptop already has permission to read this package, for example from an earlier sign in to `ghcr.io`. Then you do not see the refusal of the video. Nothing is wrong, and you can go on to "Start the shop".

There are two ways to go on. Read both before you choose.

## Way 1: make the package public

> **THIS CANNOT BE UNDONE.**
> A public package can never be made private again. Everyone can then download every version of this package, without signing in.

Before you decide, check what is in the image: the web server `nginx`, which anyone can download already, and our page file `index.html`. The file `.dockerignore` keeps our other files out. Read your page file once more. On the package page, click "View and manage all versions" and look at the list: making the package public shows every version in it, also older ones. If the page file holds anything that you do not want to show to everyone, or if you are not sure what a version contains, do not make the package public. Use way 2.

The clicks:

1. On the package page, on the right side, click "Package settings".
2. Go to the bottom of the page, to the red part "Danger Zone". The line "Change package visibility" says "This package is currently private." Click "Change visibility".
3. A small window with the title "Change package visibility" opens. Choose "Public" ("Make this package visible to anyone.").
4. In the field "Please type shop-practice to confirm", type the name of the package: `shop-practice`.
5. Click "I understand the consequences, change package visibility".
6. Go back to the package page. The word beside the name should now be "Public".

**"Public" is grey and cannot be chosen?** This happened to us in the recording. Under "Public" stood the line "Setting is disabled by organization administrators." The reason and the repair are in the part "When something goes wrong", near the end of this guide.

Then run the same download again:

```sh
docker pull ghcr.io/OWNER/shop-practice:1.0.N
```

Now Docker downloads the image. In our recording, the answer ended with these three lines. The long code in the first one is the digest of the image (see "Side facts").

```
Digest: sha256:6f87b421d4e0bec80424a54127c9b3188d22e2fba783fcbcc91b59536cc95cd6
Status: Downloaded newer image for ghcr.io/hanzomon-inc/shop-practice:1.0.7
ghcr.io/hanzomon-inc/shop-practice:1.0.7
```

Yours shows your own digest, `OWNER` and `N`. If the image is already on this computer, Docker says `Status: Image is up to date for` and the name.

If the download worked, skip way 2 and go on to "Start the shop".

## Way 2: keep the package private

We did not record this way, and we have not tried it ourselves. The steps follow [GitHub's documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

Then each person who downloads the image needs a GitHub account that may read the package, and a token of their own. GitHub makes the token for the job, and that one ends with the job. To download a private image on your computer, you make your own token.

1. On GitHub, click your profile picture, then Settings, then Developer settings, then Personal access tokens, then Tokens (classic).
2. Click "Generate new token", then "Generate new token (classic)".
3. Give it a name, choose a short expiration date, and select only `read:packages`.
4. A token works like a password. Before the next click, make sure that nobody else sees your screen. Never put the token into a file of the repository.
5. Click "Generate token". Leave this page open, and do not copy the token yet.

On the computer where you want to run the shop, sign in. Replace `USERNAME` with your GitHub account name:

```sh
docker login ghcr.io -u USERNAME
```

Wait until Docker asks for `Password:`. Only now copy the token from the page on GitHub, paste it at this question and press Return. Nothing appears on the screen while you paste. Should appear: `Login Succeeded`. Never paste the token at another place in the terminal.

Then run the `docker pull` command again. When you have finished the exercise, you can sign out with `docker logout ghcr.io`, and delete the token on the same page of GitHub where you made it.

## Start the shop

You need Docker with Linux containers, on a computer with an Intel or AMD processor or an Arm processor (for example a newer Mac). The port 8090 and the name `shop-from-registry` must be free. Look at the names of your containers first:

```sh
docker ps -a
```

If `shop-from-registry` stands in the column NAMES, you already have a container with this name. Leave it as it is, and use another name after `--name` in the three commands below.

```sh
docker run -d --name shop-from-registry -p 8090:80 ghcr.io/OWNER/shop-practice:1.0.N
```

Should appear: one line with a long code of letters and numbers. That is the number of the new container. Yours is different from ours.

| Part | Meaning |
|---|---|
| `docker run` | starts a container from an image. Docker downloads the image first only if it is missing on this computer |
| `-d` | run in the background, so that the terminal is free again |
| `--name shop-from-registry` | a name for the container, so that we can stop it later |
| `-p 8090:80` | the address `localhost:8090` on this computer leads to the web server in the container, which listens on port 80 |

Open the browser on the same computer at http://localhost:8090 . You should see the shop page from the repository: the heading "My shop", and under it "Open every day", "Free delivery this week" and "New: gift cards". That is what we saw in the recording.

While the container runs, other computers in the same network may be able to open this page too. It is only our practice page, but stop the container when you have seen it. If you want only this computer to reach it, write `-p 127.0.0.1:8090:80` in place of `-p 8090:80`.

| What you see | What to do |
|---|---|
| `The container name "/shop-from-registry" is already in use` | You already have a container with this name. It was not made by the command above. Do not remove it without looking. Use another name after `--name`, in this command and in the two commands below. |
| `port is already allocated` or `address already in use` | Another program uses the port. The failed command has still made a container with our name, which does not run. Remove it with `docker rm shop-from-registry`. Then run the command again with another number before the colon, for example `8091:80`, and open http://localhost:8091 . |
| `Cannot connect to the Docker daemon` | Start Docker Desktop and wait until it is running. |

When you have seen the page, stop the container and remove it. Run these two commands only if the `docker run` command above worked:

```sh
docker stop shop-from-registry
docker rm shop-from-registry
```

Each command answers with the name of the container.

## The staging shop, for those who want to try it now

This part is not in the video. The next videos build on it. We did not record these steps, and we have not tried them ourselves yet. They need the practice cluster of video 1 on your own computer, and a public package. Do not run them in a cluster that other people use.

A new terminal does not know the cluster of video 1. Use the same `KUBECONFIG` line as in video 1. If you chose another file name there, use that name here too.

```sh
cd ~/practice/cicd
export DOCKER_CONTEXT=desktop-linux
export KUBECONFIG="$HOME/practice/kubeconfig"
kubectl config current-context
```

Continue only if the answer is `kind-practice` (or `kind-` and the name that you chose in video 1). If it is something else, stop here.

Look at the settings file of the staging shop, and then open it:

```sh
cat staging/deployment.yaml
nano staging/deployment.yaml
```

Change the line that starts with `image:` so that it says `image: ghcr.io/OWNER/shop-practice:1.0.N`. Save and close. Then:

```sh
kubectl apply -f staging/deployment.yaml
kubectl rollout status deployment/shop -n staging
kubectl get deployments -n staging -o wide
kubectl port-forward service/shop 8081:80 -n staging
```

The second command should end with `deployment "shop" successfully rolled out`. The third shows the full name of the image in the column IMAGES. The cluster downloads the image by itself. It needs no token, because the package is public. The browser at http://localhost:8081 shows the page of the repository. Press Control + C to end the last command.

If the second command waits and does not end, press Control + C and run `kubectl get pods -n staging`. `ErrImagePull` or `ImagePullBackOff` means that the cluster could not get the image: check the name and the tag in the settings file, and that the package is public.

## Side facts, for those who want them

- **Platforms.** A platform names the operating system and the kind of processor that an image is built for. We build two versions under one tag: `linux/amd64` (Intel and AMD processors) and `linux/arm64` (Arm processors, for example newer Macs). Docker chooses the fitting one when it downloads. If you add a `RUN` line to the `Dockerfile` later, the job may need one more ready-made program before the build, `docker/setup-qemu-action`. More: https://docs.docker.com/build/building/multi-platform/
- **Why the tag starts with `1.0.`** Version numbers are often written in three parts, and many tools expect that. Kargo, the tool of video 12, sorts such tags to find the newest one. We keep the first two parts fixed in this series, and GitHub counts the last one. In video 1 we counted `shop:10`, `shop:11` by hand.
- **Numbers.** A new workflow starts at 1. The number belongs to the run, and runs for pull requests count too. So some numbers have no image: in our recording, runs 1 to 6 built no image, and the first image has the tag `1.0.7`.
- **Digest.** The package page also shows the word "Digest". Behind it is a long code that starts with `sha256:`. It is calculated from the content of the image. A tag can be put on another image later; a digest always means this one image.
- **Why not `latest`.** With the tag `latest`, the name does not say which version runs, and going back to an older version is harder ([Kubernetes documentation](https://kubernetes.io/docs/concepts/containers/images/)).
- **Running an old run again.** If you click "Re-run all jobs" on a finished run, GitHub keeps the same run number. The image job then uses the same tag again. The page comes from the same commit, but the web server image under its tag may have changed, so the new image can be a different one under the old tag. The rule of video 1 stays: every change gets a new tag. For a new change we make a new commit and get a new run. We do not use "Re-run all jobs" to release something.
- **Ready-made programs from other people.** The image job uses four of them, and its token may store packages. A harmful version of one of these programs could use the token to store a different image under our name. That is why the file of this guide names an exact commit for each program. Videos 6 and 21 have this topic. The versions are [checkout 7.0.1](https://github.com/actions/checkout/releases/tag/v7.0.1), [login-action 4.8.0](https://github.com/docker/login-action/releases/tag/v4.8.0), [setup-buildx-action 4.4.1](https://github.com/docker/setup-buildx-action/releases/tag/v4.4.1) and [build-push-action 7.4.0](https://github.com/docker/build-push-action/releases/tag/v7.4.0).
- **Prices.** On 2 January 2027, GitHub's billing page says that GitHub Packages is free for public packages, and that storage for container images in the Container registry is free at the moment: https://docs.github.com/en/billing/concepts/product-billing/github-packages . Prices can change, so read the page yourself.
- **More about public and private packages:** https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility

## When something goes wrong

| What you see | What to do |
|---|---|
| The image job has a red cross | See the table "If the image job fails" in the part "Commit, pull request, merge". |
| `unauthorized` at `docker pull` | The package is private and Docker is not signed in. Choose way 1 or way 2. If the package is public already, compare the name with the command on the package page: a wrong name or tag gives an error too. |
| "Public" is grey in the window "Change package visibility" | See below. |
| `Cannot connect to the Docker daemon` | Start Docker Desktop and wait until it is running. |
| `fatal: not a git repository` | You are in another folder. Run `cd ~/practice/shop`. |

### "Public" cannot be chosen

In our recording, the repository and the package belong to an organization. When we opened the window "Change package visibility" for the first time, "Public" was grey, and under it stood: "Setting is disabled by organization administrators." We could not make the package public.

The reason: an organization on GitHub has a setting that says which kinds of packages its members may make. Ours allowed only private packages.

What we did:

1. An administrator of the organization opened the settings of the organization, clicked "Packages" on the left, and allowed "Public" under "Package creation". (We have no picture of this page. The way is described in [GitHub's documentation](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility).)
2. We opened "Change visibility" again. Now "Public" could be chosen. We typed the name of the package and clicked the button, as in way 1.
3. The administrator switched the setting of the organization off again. The package stayed public.

What this means for you:

- GitHub's documentation describes this setting only for organizations. Its steps for a package in a personal account have no such setting. So with your own personal account, you should not see this.
- If you do see it, only an administrator of the organization can change it. Ask them. Do not try to go around it. If they say no, use way 2.
- The setting is for the whole organization. Allow public packages only for as long as you need it, and switch it off again afterwards.
- Switching it off does not make the package private again. A public package cannot be made private again.

## Keep it or remove it

Keep the folder `~/practice/shop`, the repository and the package for the next videos.

If you stop here and want to remove the package: on the package page, click "Package settings", and in the "Danger Zone" click "Delete this package". Delete only the package that you made for this exercise, and expect that it is gone for good.

# Video 3: GitHub Actions for Beginners: Your First Workflow and Test

We add one small file to our repository. From then on, GitHub runs our test for every pull request, and again when we merge into the main branch. Then we break the heading on purpose, and GitHub shows a red cross.

You do not have to type along. Watching is enough. This video needs no Docker and no cluster.

The commands are for a Mac. We ran them on 1 and 2 January 2027. The computer at GitHub that ran our test used Ubuntu 26.04. Your output can look a little different: times, the short numbers of the commits and the name of your account are never the same as ours.

Run one command at a time and read the answer before you go on. If a command fails, stop and repair the problem first. Only the red cross on the pull request "Add gift cards" is on purpose.

**Names in this guide.** `OWNER` stands for the name of your own GitHub account. In the video, the owner is our organization, so you see `Hanzomon-Inc/shop-practice` there.

## What you need

Everything from the [guide of video 2](../video-02/README.md): a GitHub account, Git 2.28 or later, GitHub CLI, the name and the noreply address from GitHub that you set in Git, and the login with `gh auth login`. Windows: use Git Bash.

You also need the repository `shop-practice` as it is at the end of video 2: in the folder `~/practice/shop` on the laptop, and on GitHub, with six commits and the pull request merged.

**If you missed video 2:** follow its guide from "What you need" to the end of "Share it on GitHub". This includes the part "The editor nano". Stay in the folder `~/practice/shop`, on the branch `main`. Then add one line by hand. Open the page file with `nano index.html`, add the last line `<p>Free delivery this week</p>`, save, and then run:

```sh
git add index.html
git commit -m "Add free delivery"
git push
```

Your history is then shorter than ours: three commits at this point, not six. The numbers of your pull requests start at 1 and not at 2. So where this guide says pull request #2, yours is #1, and where it says #3, yours is #2. Everything else is the same.

## Before we start

If you chose another folder than `~/practice/shop` in video 2, use that folder here too.

Go to the shop folder, and make sure that the main branch on the laptop is up to date:

```sh
cd ~/practice/shop
git switch main
git pull
cat index.html
```

Should appear: `Already on 'main'` (or `Switched to branch 'main'`), then `Already up to date.`, and then the page file:

```
<!doctype html>
<title>My shop</title>
<h1>My shop</h1>
<p>Open every day</p>
<p>Free delivery this week</p>
```

## The workflow file

A workflow is work that GitHub does for us automatically. We describe it in a file. GitHub only finds this file in a folder with the exact name `.github/workflows`, and the file name must end with `.yml` or `.yaml`.

First a new branch, then the folder:

```sh
git switch -c add-workflow
```

Should appear: `Switched to a new branch 'add-workflow'`

```sh
mkdir -p .github/workflows
ls .github/workflows
```

Both commands print nothing: the folder is new and empty. If `ls` shows a file, you already have a workflow. Read it first, and do not replace it without looking.

Now make the file:

```sh
nano .github/workflows/ci.yml
```

Copy the text below, paste it into nano, save with Control + O and Return, and close with Control + X. The same text is in the file [`ci.yml`](ci.yml) beside this guide.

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
```

**One difference to the video.** The video shows the short form `actions/checkout@v7`. The file here names the exact commit of version 7.0.1 instead, as our public repository does; both run the same program today, and video 6 explains the long code.

Read the file once more:

```sh
cat .github/workflows/ci.yml
```

It must look exactly like the text above. The spaces at the start of each line show which line belongs to which. If lines have moved to the left or to the right, open the file again and repair them.

### What each line does

| Line | Meaning |
|---|---|
| `name: ci` | the name that GitHub shows for this workflow |
| `on:` | WHEN the workflow runs |
| `pull_request:` | when a pull request is opened, opened again after it was closed, or gets new commits. GitHub tests the files as they would be after the merge. If the two branches have a conflict, this run does not start until the conflict is repaired; our pull requests have none |
| `push:` with `branches: [main]` | when commits arrive in the main branch; a merge is such a push |
| `permissions:` with `contents: read` | the workflow may read our files on GitHub, and gets no permission to change them |
| `jobs:` | holds the jobs; a job is one piece of work, done on one computer |
| `test:` | the name that we chose for our job |
| `runs-on: ubuntu-latest` | WHERE: on a computer at GitHub, called a runner, with the version of Ubuntu that GitHub uses for the name `ubuntu-latest` at the moment |
| `steps:` | WHAT the job does, in order |
| `uses: actions/checkout@...` | runs a ready-made program from GitHub with the name checkout; it copies our files to the runner |
| `run: sh check.sh` | runs our own command: the test |

For a public repository, the standard runners of GitHub are free ([GitHub's page on billing for Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions), seen on 2 January 2027).

## The first run

```sh
git add .github/workflows/ci.yml
git commit -m "Add a workflow"
```

Should appear:

```
[add-workflow 410ce62] Add a workflow
 1 file changed, 15 insertions(+)
 create mode 100644 .github/workflows/ci.yml
```

```sh
git push -u origin add-workflow
```

Should appear, among other lines:

```
remote:      https://github.com/OWNER/shop-practice/pull/new/add-workflow
 * [new branch]      add-workflow -> add-workflow
branch 'add-workflow' set up to track 'origin/add-workflow'.
```

**If the push is refused** with a message that names the `workflow` scope, GitHub needs your permission to take workflow files from this login. Run the command below, approve the request in the browser, and push again. We did not need it in our recording.

```sh
gh auth refresh -s workflow
```

Now on GitHub:

1. Load the page of the repository. In the yellow box, click "Compare & pull request". The title is `Add a workflow`. Click "Create pull request".
2. Look at the lower part of the pull request, and only look. A line with the name `ci / test (pull_request)` appears. At first it has a yellow dot, and above it GitHub says "Some checks haven't completed yet". After some seconds, the dot becomes a green tick and the text becomes "All checks have passed".
3. Under the repository name, click "Actions". You should see the list "All workflows" with one run, "Add a workflow", and a green tick. Under it stands `ci #1`: it is run number 1 of our workflow.
4. Click the run. You see a box with the name `test`. That is our job. Click it.
5. You see the log of the job, a list of lines: "Set up job", then a line that starts with "Run actions/checkout", then "Run sh check.sh", and two lines that GitHub adds at the end. Click "Run sh check.sh". You should see `CHECK PASSED`.

In the video, the second line of the list says "Run actions/checkout@v7". With the file of this guide, the long code stands there in place of `v7`.

**No line with `ci` after a minute?** Check the folder name `.github/workflows` (with a dot at the start and an s at the end) and the ending `.yml`. Then check that the tab "Actions" exists. If it does not, Actions is turned off. In your practice repository, click "Settings", then on the left "Actions" and "General", and allow Actions there.

## The merge

Go back to the pull request. At the bottom, click "Merge pull request" (with "Create a merge commit", as in video 2), then "Confirm merge", then "Delete branch".

Click "Actions" again. There is a second run, with a name that starts with "Merge pull request #2", on the branch `main`. Wait for its green tick. So GitHub tested the pull request, and tested again when we merged into the main branch.

## A broken heading

Back on the laptop. We get the merge, and make a new branch:

```sh
git switch main
git pull
```

Should appear at the end:

```
Fast-forward
 .github/workflows/ci.yml | 15 +++++++++++++++
 1 file changed, 15 insertions(+)
 create mode 100644 .github/workflows/ci.yml
```

```sh
git switch -c gift-cards
```

Should appear: `Switched to a new branch 'gift-cards'`

Open the page file. Add a new last line, `<p>New: gift cards</p>`. And on purpose, delete the `p` of "shop" in the heading, so that it says `<h1>My sho</h1>`. Save and close.

```sh
nano index.html
cat index.html
```

Should appear:

```
<!doctype html>
<title>My shop</title>
<h1>My sho</h1>
<p>Open every day</p>
<p>Free delivery this week</p>
<p>New: gift cards</p>
```

We do not run the test on the laptop this time. We want to see whether GitHub runs it for us.

```sh
git add index.html
git commit -m "Add gift cards"
```

Should appear:

```
[gift-cards 72e56cb] Add gift cards
 1 file changed, 2 insertions(+), 1 deletion(-)
```

If Git says that there is nothing to commit, the page file was not saved.

```sh
git push -u origin gift-cards
```

Should appear near the end: `* [new branch]      gift-cards -> gift-cards`, and then `branch 'gift-cards' set up to track 'origin/gift-cards'.`

On GitHub:

1. In the yellow box, click "Compare & pull request", then "Create pull request". The title is `Add gift cards`.
2. Look at the lower part of the pull request. After some seconds you should see a red cross, the text "All checks have failed", and the line `ci / test (pull_request)` with "Failing".
3. Click that line. GitHub opens the log, with the failed part already open. If it is closed, click "Run sh check.sh". You should see:

```
CHECK FAILED: the heading My shop is missing
Error: Process completed with exit code 1.
```

The first line is the message of our test. The second line is from GitHub. A command gives back a number when it ends, called the exit code: 0 means that it worked, any other number means that it failed. Our `check.sh` gives back 1 when the heading is missing, and so GitHub marks the job as failed.

4. Go back to the pull request. The button "Merge pull request" is still there, now grey and no longer green. GitHub does not stop us, because our repository has no rule that requires the test. **We do not merge.** We repair the page first.

## The repair

On the laptop, open the page file and put the `p` back, so that the heading is `<h1>My shop</h1>` again. Save and close. Then run the test:

```sh
nano index.html
sh check.sh
```

Should appear: `CHECK PASSED`. If you see `CHECK FAILED`, open the page file again and look for `<h1>My shop</h1>`. Check the capital letter, the space and both tags.

```sh
git add index.html
git commit -m "Repair the heading"
```

Should appear:

```
[gift-cards 3dd8093] Repair the heading
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```sh
git push
```

The last line should end with `gift-cards -> gift-cards`.

Load the pull request again. It lists two commits now, "Add gift cards" and "Repair the heading". GitHub has started the workflow again, because the pull request got a new commit. Wait for the green tick and "All checks have passed".

Then merge as before: "Merge pull request", "Confirm merge", "Delete branch".

Click "Actions". You should see five runs, the newest on top:

| Run | Name | Branch | Result |
|---|---|---|---|
| `ci #5` | Merge pull request #3 ... | `main` | green tick |
| `ci #4` | Add gift cards | `gift-cards` | green tick |
| `ci #3` | Add gift cards | `gift-cards` | red cross |
| `ci #2` | Merge pull request #2 ... | `main` | green tick |
| `ci #1` | Add a workflow | `add-workflow` | green tick |

Your numbers can be different, for example if you pushed more often than we did. That is no problem. If you started without video 2, the pull requests have the numbers 1 and 2, and the five runs are the same.

At the end, bring the laptop up to date:

```sh
git switch main
git pull
git log --oneline
```

The last command should show 11 lines, the newest on top. Each line starts with the short number of the commit. In the first line, the text after it starts with `Merge pull request #3`. If you started without video 2, you see 8 lines, and `#2` in the first one. If the terminal does not take new commands after the list, press the key q.

## When something goes wrong

| What you see | What to do |
|---|---|
| `fatal: not a git repository` | You are in another folder. Run `cd ~/practice/shop`. |
| The push is refused and the message names the `workflow` scope | Run `gh auth refresh -s workflow`, confirm in the browser, push again. |
| No run starts | Check the folder name `.github/workflows` and the ending `.yml`. Check that the tab "Actions" exists. |
| The run has a red cross at once, and the log does not show our test | The workflow file has a mistake, often in the spaces at the start of a line. Compare it with the file `ci.yml` of this guide. |
| The first pull request has a red cross at "Run sh check.sh" | The page file in your repository has no heading `<h1>My shop</h1>`. Repair it as in "The repair". |
| No yellow box on GitHub | Click "Pull requests", then "New pull request", and choose your branch. |

## Keep it

Nothing has to be removed. We use the folder `~/practice/shop` and the repository `shop-practice` again in video 4.

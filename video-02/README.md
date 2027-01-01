# Video 2: Git and GitHub for Beginners: Commit, Push, Pull Request

We save versions of our shop folder with Git, and share them on GitHub. Then we make a change on a branch, show it in a pull request, find a mistake there, repair it and merge it.

You do not have to type along. Watching is enough. This video needs no Docker and no cluster.

The commands are for a Mac. We ran them on 1 January 2027 with Git 2.39.3 and GitHub CLI 2.96.0. Your output can look a little different: times, the short numbers of the commits and the name of your account are never the same as ours.

Run one command at a time and read the answer before you go on. If a command fails, stop and repair the problem first.

**Names in this guide.** `OWNER` stands for the name of your own GitHub account. In the video, the owner is our organization, so you see `Hanzomon-Inc/shop-practice` there. The repository has the name `shop-practice`. You may choose another name, but then you must use it in every command.

## What you need

| Tool | What it does | Install |
|---|---|---|
| A GitHub account | the website where we keep the repository; a free account is enough | https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github |
| Git, version 2.28 or later | saves versions of the files in a folder | https://git-scm.com/downloads |
| GitHub CLI (`gh`) | signs us in to GitHub from the terminal; we use it only for that | https://cli.github.com/ |

The editor `nano` and the programs `sh` and `grep` are already on a Mac.

Windows: use Git Bash, not the normal command window. Git Bash is installed together with Git for Windows. The Git commands are the same. Only `open` is for a Mac: on Windows, open the folder in the File Explorer.

To open a terminal on a Mac, press Command + Space, type Terminal and press Return. Then check the two tools:

```sh
git --version
gh --version
```

Each command should show a version. If `git --version` shows a number lower than 2.28, install a newer Git first.

Sign in to GitHub in your browser before you start.

## The files

1. On the main page of this repository on GitHub, click Code, then Download ZIP. Open the downloaded ZIP file.
2. Make the folder for our work, and look at what is in it:

```sh
mkdir -p ~/practice/shop
ls -a ~/practice/shop
```

The sign `~` means your home folder. The answer should show only `.` and `..`, which means that the folder is empty.

Is there already something in it? Then stop, and do not replace your own files. Choose another folder name, for example `~/practice/shop2`, and use it in every command of this guide and of the guides for videos 3 and 4.

3. Open the folder in the Finder:

```sh
open ~/practice/shop
```

4. Copy the four files inside `video-02/start` into it. Copy only these four files, and no folders.

| File | What it is |
|---|---|
| `index.html` | the page file: the text of the shop page |
| `check.sh` | the test: is the heading "My shop" in the page? |
| `Dockerfile` | says how the image is made (we use it again in video 4) |
| `README.md` | a short text about the shop |

This is a new folder, separate from `~/practice/cicd` of video 1. Keep that one as it is.

## The editor nano

`nano index.html` opens a file in the terminal. Move with the arrow keys. To save, press Control + O and then Return. To close, press Control + X.

## Save a change with Git

Go to the shop folder and list the files. In the video we type `cd`, `cd practice` and `cd shop`. The one command below goes to the same place.

```sh
cd ~/practice/shop
ls
```

Should appear:

```
Dockerfile
README.md
check.sh
index.html
```

If a file is missing, copy the four files again.

**Tell Git to look after this folder.** The part `-b main` gives the first branch the name `main`. Branches are explained later in this guide.

```sh
git init -b main
```

Should appear: `Initialized empty Git repository in` and then the path of your folder, ending with `practice/shop/.git/`.

If Git prints an error about the option `-b`, your Git is older than 2.28. Install a newer one.

**Tell Git your name and email.** Git writes both into every commit. Our repository will be public, so anyone can read them. For this reason, we do not use our private email address. GitHub gives every account an address that shows no private email. This is how to find it:

1. On GitHub, click your profile picture at the top right, then Settings.
2. On the left, click Emails.
3. Select "Keep my email addresses private". (The label is from [GitHub's documentation](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address).)
4. The page now shows your address for commits. It ends with `@users.noreply.github.com`. It usually starts with a number and your account name, in the form `ID+USERNAME`. On an older account it may start with the account name only. Copy the whole address, exactly as GitHub shows it.

Then type the two lines below, with your values inside the quotation marks. For the name, you can use your account name or any name that you want to show in public.

```sh
git config --local user.name "YOUR NAME"
git config --local user.email "ID+USERNAME@users.noreply.github.com"
```

Both commands print nothing. `--local` means: only for this folder. Now read the two values back:

```sh
git config user.name
git config user.email
```

You should see the two values that you typed. If the email is not the address from GitHub, type the second line again. Do this before the first commit: a new setting changes only the commits that you make after it.

**Look at the four files once more.** Everything that we commit becomes public. Check that none of the files holds a password or other private information. The four files of this guide hold none.

**The first commit.** With `git add` we choose the changes for the next version. With `git commit` we save it. The text after `-m` is the note.

```sh
git add Dockerfile README.md check.sh index.html
```

This prints nothing. If Git says that a file does not exist, check the spelling and the capital letters.

```sh
git commit -m "Start of the shop"
```

Should appear (your short number is different):

```
[main (root-commit) e8cb172] Start of the shop
 4 files changed, 22 insertions(+)
 create mode 100644 Dockerfile
 create mode 100644 README.md
 create mode 100644 check.sh
 create mode 100644 index.html
```

If Git asks who you are, set the name and the email first, as above.

**The change.** Open the page file, and change `Open Monday to Friday` to `Open every day`. Save and close.

```sh
nano index.html
```

Ask Git what is different since the last commit. (To be exact: it shows the changes that we have not yet chosen with `git add`.)

```sh
git diff
```

Should appear, among a few other lines:

```
-<p>Open Monday to Friday</p>
+<p>Open every day</p>
```

The line with the minus is the old line. The line with the plus is the new line. If nothing appears, run `cat index.html`. If the old text is still there, the page file was not saved in nano: change it and save it again.

**The second commit.**

```sh
git add index.html
git commit -m "Open every day"
```

Should appear:

```
[main 67081c7] Open every day
 1 file changed, 1 insertion(+), 1 deletion(-)
```

**The history.**

```sh
git log
```

You should see two commits, the newest on top. Each one shows Author, Date and your note. The long number in the first line is the number of the commit. If the list stays open and the terminal does not take new commands, press the key q.

**Read both lines that start with `Author`.** They must show the name and the address from GitHub that you chose, and no private email. This is what everyone will see after the push. If a private address is there, do not push. A changed setting does not repair commits that are already made. For this exercise, the simple way is to start again in a new, empty folder with the four files.

## Share it on GitHub

**One thing to know first.** The repository will be public. Anyone can read its files, and also the name and the email in the commits.

**1. The empty repository.** On GitHub, click the plus icon at the top right, then "New repository". On the page "Create a new repository":

| Field | What we choose |
|---|---|
| Owner | your own account |
| Repository name | `shop-practice` |
| Choose visibility | Public |
| Add README | Off |
| Add .gitignore | No .gitignore |
| Add license | No license |
| Choose hash algorithm (if GitHub shows it) | leave it as it is, SHA-1 |

Then click "Create repository". You should see an empty repository with a blue box that starts with the words "Quick setup".

If GitHub shows files, the repository is not empty. Make a new one with another name, and leave the three options off.

**2. The address.** In the box "Quick setup", click "HTTPS". The address beside it has this form. Copy it.

```
https://github.com/OWNER/shop-practice.git
```

**3. Sign in from the terminal.**

```sh
gh auth login
```

The program asks a few questions. Move with the arrow keys and press Return to choose. The words can differ a little with the version of the program.

| Question | Answer |
|---|---|
| Where do you use GitHub? | GitHub.com |
| What is your preferred protocol for Git operations on this host? | HTTPS |
| Authenticate Git with your GitHub credentials? | Y |
| How would you like to authenticate GitHub CLI? | Login with a web browser |

The terminal shows a one-time code. Press Return, and the browser opens. Enter the code there and approve the request. Back in the terminal, look for the words `Logged in as` and your account name.

The code is only for you. Do not show it to anyone, and never put a password or a token into a file of the repository.

If the answer is `command not found`, install GitHub CLI (see "What you need").

**4. Save the address on the laptop.** Go back to the box "Quick setup" in the browser and copy the HTTPS address again, because the one-time code may have replaced it. Check that it holds your own account name and `shop-practice`. Then type `git remote add origin`, then a space, then paste the address. `origin` is a short name for this address.

```sh
git remote add origin https://github.com/OWNER/shop-practice.git
```

This prints nothing. If Git says `remote origin already exists`, stop. In a new practice folder that should not happen. Run `pwd` and `git remote -v`, and read both answers. Continue only if you are in your practice folder and the address is the one of your own new repository. If you are in another folder, go to `~/practice/shop`.

**5. Send the commits.** Sending commits from the laptop to GitHub is called a push.

```sh
git push -u origin main
```

Should appear at the end:

```
To https://github.com/OWNER/shop-practice.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

If the push is refused because the repository on GitHub already has commits: make a new, empty repository with another name, run `git remote set-url origin` with its HTTPS address, and push again. Do this only in your practice folder.

**6. Look on GitHub.** Load the page of the repository again. You should see the four files. Above them, on the right, is a small clock with "2 Commits". Click it. You see the two commits, with who, when and the note. Click the commit "Open every day". GitHub shows the old line in red with a minus, and the new line in green with a plus.

## A branch

A branch lets us make commits without changing the other branches. We already have one branch, `main`. Now we make a second one. The part `-c` means create.

```sh
git switch -c free-delivery
```

Should appear: `Switched to a new branch 'free-delivery'`

Open the page file and add a new last line: `<p>Free delivery this week</p>`. Save and close.

```sh
nano index.html
git add index.html
git commit -m "Add free delivery"
```

Should appear:

```
[free-delivery cb37310] Add free delivery
 1 file changed, 1 insertion(+)
```

Now we watch the page file while we switch between the two branches. Nothing gets lost: the new line is saved in the commit.

```sh
cat index.html
```

The last line is `<p>Free delivery this week</p>`.

```sh
git switch main
cat index.html
```

Should appear: `Switched to branch 'main'`, then `Your branch is up to date with 'origin/main'.` The page file now ends with `<p>Open every day</p>`. The new line is not there, because the main branch does not have that commit.

```sh
git switch free-delivery
cat index.html
```

Should appear: `Switched to branch 'free-delivery'`. The new line is there again.

If Git refuses to switch, or the new line is still there on `main`: run `git switch free-delivery`, finish the commit "Add free delivery", and then switch again.

## A mistake, on purpose

We are on the branch `free-delivery`. Open the page file and delete the line `<p>Open every day</p>`. Save and close.

```sh
nano index.html
cat index.html
```

Should appear:

```
<!doctype html>
<title>My shop</title>
<h1>My shop</h1>
<p>Free delivery this week</p>
```

Now the test:

```sh
sh check.sh
```

Should appear: `CHECK PASSED`. The test looks only for the heading. It knows nothing about the opening days.

```sh
git add index.html
git commit -m "Tidy the page"
```

Should appear:

```
[free-delivery bfcb618] Tidy the page
 1 file changed, 1 deletion(-)
```

Send the branch to GitHub:

```sh
git push -u origin free-delivery
```

Should appear, among other lines:

```
remote: Create a pull request for 'free-delivery' on GitHub by visiting:
remote:      https://github.com/OWNER/shop-practice/pull/new/free-delivery
 * [new branch]      free-delivery -> free-delivery
branch 'free-delivery' set up to track 'origin/free-delivery'.
```

## The pull request

First look at the main branch on GitHub. Load the page of the repository and click `index.html`. It still says "Open every day" and has no line about free delivery. Our two new commits are on GitHub, but only on the branch `free-delivery`. Go back to the page of the repository.

1. Load the page of the repository on GitHub. A yellow box says that `free-delivery` had recent pushes. Click "Compare & pull request" in it. No yellow box? Click "Pull requests" under the repository name, then "New pull request", and choose `free-delivery`.
2. On the page "Open a pull request", the top line should show `base: main` and `compare: free-delivery`. Under "Add a title", type `Add free delivery` if it is not there already. Click "Create pull request".
3. You should see the new pull request, "Add free delivery #1", with the green word "Open".
4. Click "Files changed". You should see a green line with a plus, `<p>Free delivery this week</p>`, and a red line with a minus, `<p>Open every day</p>`.

We never wanted to remove that line. The test did not notice it. A person who reads the pull request does.

## The repair

We do not delete a commit. We make a new one. Open the page file and write the line `<p>Open every day</p>` again, above the line with the free delivery. Save and close.

```sh
nano index.html
cat index.html
```

Should appear:

```
<!doctype html>
<title>My shop</title>
<h1>My shop</h1>
<p>Open every day</p>
<p>Free delivery this week</p>
```

```sh
git add index.html
git commit -m "Put the opening days back"
```

Should appear:

```
[free-delivery c8fe66d] Put the opening days back
 1 file changed, 1 insertion(+)
```

```sh
git push
```

The last line should end with `free-delivery -> free-delivery`.

Load the pull request again. "Commits" now shows 3. "Files changed" shows only the green line. If the red line is still there, the line that you wrote is not exactly the old line, in the old place. Compare with the text above, repair it and make one more commit.

## The merge

1. In the pull request, click "Conversation" and go to the bottom of the page.
2. The green button should say "Merge pull request". If it says something else, click the small arrow beside it and choose "Create a merge commit". Then click "Merge pull request".
3. Click "Confirm merge".
4. You should see the violet word "Merged", and the text "Pull request successfully merged and closed".
5. Click "Delete branch". The commits are in the main branch now. GitHub then shows a line that says the branch `free-delivery` was deleted.

The laptop does not update by itself. We switch to the main branch, and get the new commits from GitHub:

```sh
git switch main
git pull
```

Should appear at the end:

```
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

```sh
git log --oneline --reverse
```

Should appear, with your own short numbers and your account name in the last line:

```
e8cb172 Start of the shop
67081c7 Open every day
cb37310 Add free delivery
bfcb618 Tidy the page
c8fe66d Put the opening days back
6af2a0f Merge pull request #1 from OWNER/free-delivery
```

Six lines, the oldest on top: two from before, three from our branch, and the one that GitHub made for the merge.

The branch `free-delivery` is still on the laptop. It does no harm, and we leave it.

## A teammate

The video names one more command, `git clone`. We do not run it. A teammate would run it once on their own laptop, to get all files with the whole history. The command makes a new folder with the name `shop-practice`, so they first go to a place where no folder with that name exists:

```sh
git clone https://github.com/OWNER/shop-practice.git
```

## When something goes wrong

| What you see | What to do |
|---|---|
| `fatal: not a git repository` | You are in another folder. Run `cd ~/practice/shop`. |
| `git init` prints an error about `-b` | Git is older than 2.28. Install a newer Git. |
| `git commit` asks who you are | Set the name and the email (see "Tell Git your name and email"). |
| `git diff` shows nothing | Run `cat index.html`. If the old text is still there, open the file in nano again, change it, and save with Control + O and Return. |
| `gh: command not found` | Install GitHub CLI. |
| The push asks for a user name and a password | Run `gh auth login` again, and answer Y to the question about Git. |
| `remote origin already exists` | Stop. Run `pwd` and `git remote -v`, and check that you are in your practice folder. |
| `git log --oneline --reverse` shows two lines | Run `git switch main` and then `git pull`. |
| It shows five lines, or the last line is not a merge | Another merge method was used on GitHub. Nothing is broken. Next time, choose "Create a merge commit". |
| The terminal shows a list and takes no commands | Press the key q. |

## Keep it

Keep both copies for video 3: the folder `~/practice/shop` on the laptop, and the repository `shop-practice` on GitHub.

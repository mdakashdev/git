Git remote-এর URL পরিবর্তন করতে এই কমান্ড ব্যবহার করুন:

```bash
git remote set-url origin https://github.com/username/new-repo.git
```

অথবা SSH URL হলে:

```bash
git remote set-url origin git@github.com:username/new-repo.git
```

```bash
git remote set-url origin git@github-local:mdakashdev/git.git
```

বর্তমান remote URL দেখতে:

```bash
git remote -v
```

Step 1: .gitignore-এ folder add করো

```bash
your-folder/
```

Step 2: Git tracking থেকে folder remove করো
```bash
git rm -r --cached your-folder/
```
মনে রাখবে: --cached ব্যবহার করায় তোমার local folder বা files delete হবে না। শুধু Git tracking থেকে remove হবে।
Step 3: Commit করো


```bash
git add .gitignore
git commit -m "Remove folder from git tracking"
```
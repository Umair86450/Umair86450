# Setup Steps

GitHub profile README show karne ke liye repository ka naam exactly username jaisa hona chahiye:

```text
Umair86450
```

## GitHub Website Se

1. GitHub par new repository create karein.
2. Repository name: `Umair86450`
3. Visibility: `Public`
4. `Add a README file` select kar sakte hain.
5. Is folder ka `README.md` us repository ke `README.md` me replace karein.
6. Commit changes.

Profile page par README automatically show ho jayega:

```text
https://github.com/Umair86450
```

## Terminal Se

```bash
cd /Users/muhammadumair/Desktop/github-profile-readme
git init
git add README.md SETUP.md
git commit -m "Create GitHub profile README"
git branch -M main
git remote add origin https://github.com/Umair86450/Umair86450.git
git push -u origin main
```

Note: pehle GitHub website par `Umair86450` public repo create karna zaroori hai.

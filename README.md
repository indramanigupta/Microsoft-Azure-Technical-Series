# Microsoft-Azure-Technical-Series

/
├─ docs/
│  └─ Azure_VNet_Publication_Final.pdf
├─ assets/
│  ├─ cover.png
│  ├─ vnet-diagram.png
│  └─ oauth-flow.png
├─ src/
│  └─ main/java/com/indramani/azure/
│     ├─ AzureAuthService.java
│     └─ AzureVNetClient.java
├─ .github/
│  └─ workflows/ci.yml
├─ README.md
├─ CHANGELOG.md
└─ LICENSE


1) Create local repo and push to GitHub

(If you already have a repo, set origin to your existing repo URL.)

# unzip locally if needed
unzip IG_Cloud_Architecture_Series-01.zip -d repo_local

cd repo_local/IG_Cloud_Architecture_Series-01

git init
git add .
git commit -m "chore: initial release - IG Cloud Architecture Series S01"
git branch -M main

# create a remote repository on GitHub (use the gh CLI or do it in web UI)
# with gh (replace <github-username> and <repo>):
gh repo create <github-username>/<repo> --public --source=. --remote=origin --push

# OR add remote manually if repo already exists:
# git remote add origin https://github.com/<github-username>/<repo>.git
# git push -u origin main

2) Tag and push release

git tag -a v1.0.0 -m "v1.0.0 - initial release"
git push origin v1.0.0

3) Create a GitHub release (with gh CLI)

# create a release with the draft text (RELEASE_DRAFT.md)
gh release create v1.0.0 \
  --title "IG | Cloud Architecture Series — Series_01 (v1.0.0)" \
  --notes-file RELEASE_DRAFT.md \
  --target main

4) Upload the final publication and assets to the release (optional)

# from repo root
gh release upload v1.0.0 docs/Azure_VNet_Publication_Final.pdf
gh release upload v1.0.0 assets/*.png
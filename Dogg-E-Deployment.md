## Step 1: Build Release Artifact

- Locally go to **/src** repository and execute the `releaseComponent.sh` script

  - It will automatically **checkout **the dev branch , **pull **it and create the **new release branch**

  - It will ask you to update release files:<br>
&nbsp;&nbsp;**package.json**<br>

  - It will also automatically  **commit **and **push **the changes then **delete **the local branch

❗❗❗ _In the release-notes don't list the dev's related changes_ and write customer grade text

```sh
  ./releaseComponent.sh Dogg-E_[App] 7.x.x
  App : Server || Admin || Mobile
```
- Create a PR for this branch (this will automatically start the [CI build])

- Request approval then Squash it

- When PR is approved, merged and [CI build](https://github.com/eolementhe/src/actions) is completed you can follow next deployment step

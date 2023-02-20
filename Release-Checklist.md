# Steps for making a release

## Initial Steps

1. (optional) Create a release branch and create a pull request for it against `main`.
   * This is not strictly necessary, but I have found that during the pre-release testing process multiple small bugs are uncovered. Having an unprotected branch available to push changes to allows you to iterate more rapidly. Otherwise all individual changes will need to go through the PR review and testing process.
2. Edit the file `ldm/invoke/_version.py` to bring the InvokeAI version up to the desired release number.
2. Enter the directory `installer`
2. Deactivate any active virtual environment (the next step will complain if you don't)
2. Run `create_installer.sh` from within its directory. It does four things:
    * It asks you whether you wish to tag the current with the release number.
      * If you agree, it will commit any uncommitted changes, tag with the semantic tag `vX.X.X` (based on `_version.py`), and also add the tag `v2.3-latest`. The latter is hard-coded in the script, and is designed for updates. When a user calls `update-invokeai` it will offer the option of updating to `v2.3-latest`, wherever it happens to be.
    * It builds a wheel of the entire InvokeAI distribution
    * It packs the wheel up into a zip file named `InvokeAI-installer-v2.3.0.zip`
3. If you are happy with what `create_installer.sh` did, do `push origin` and `push origin --tags`. The script does **not** push for you.
3. Go to the [InvokeAI Releases Page](https://github.com/invoke-ai/InvokeAI/releases) and push the _Draft New Release_ button.
4. You will be prompted to select or create a tag for the release. Select the one chosen in step (2).
5. Write the release notes. There is a GitHub button labeled _Generate release notes_ that will automatically insert the changelog and new contributors. I use this to generate the bottom half of the release notes, and the tried and true method of cutting and pasting from the previous release notes to write the intro.
6. Upload the zip file created in step 4 into the Assets section of the release notes. I also like to upload them into the body of the release notes, since it can be hard for users to find the Assets section.
7. Check the _Set as a pre-release_ and _Create discussion item` checkboxes at the bottom of the release page, and Save.
8. Announce the pre-release in Discussion and Discord.

## Revisions

When a change has been made to the release branch, bump up the version number in `_version.py` and repeat steps 4-9. Generally you only need to upload the new versions of the zip file and let the users know that a change has been made. Use the popup menu on the upper left of the release page to update the pre-release to the new version-patchlevel tag. 

Iterate this process until you are ready to finalize the release.

## Final Release

Approve the release branch's PR and merge into `main`. Now, working in the `main` branch:

1. Set the PATCH variable to an empty string in `create_installer.sh`. This will create a tag named `vX.X.X` without the candidate patch level.
2. Run `create_installer.sh` to do the final tagging and zip file generation.
3. Open the pre-release page in edit mode and upload the final zip files.
4. Uncheck _Set as pre-release` and check `Set as the latest release`.
5. Save, and the release is done!

## Publicity

1. Create a Discussion announcement
2. Announce on Discord and Reddit
3. Produce and release a YouTube video, if appropriate.



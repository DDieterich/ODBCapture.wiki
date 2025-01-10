
### Create a new release

1. Complete all merges to "main" branch.
2. Review/Update folders.
    * builds
    * apex
    * docs
3. Create "diff" folder (ex. diff/V1.0)
    * Upgrade from (ex. diff/V1.0/Upgrade_from_V0.0)
    * Downgrade to (ex. diff/V1.0/Downgrade_to_V0.0)
5. Create Release Notes (ex. diff/V1.0/Release_Notes.txt).
    ```
    ## V1.0 Release Notes
    
    ### Overview:
    
    ### Details:
    ```
6. Generate Release Notes Content
    ```
    git fetch --all
    git log V0.0..main --pretty=format:"%s" | sort -u
    ```
7. Review/Update/Test "diff" folder contents.
    ```
    git diff --name-only V0.0..main | grep -Ev '^builds/.*/.*(log|xml)$'
    git diff -w V0.0..main <file-name>
    ```
8.  Zip the following files/folders from "main" branch (ex. "ODBCapture_V1.0.zip").
    * grb_linked_install_scripts/
    * grbdat/
    * grbjava/
    * grbras/
    * grbsdo/
    * grbsrc/
    * grbxrep/
    * README.md
9. Go to https://github.com/DDieterich/ODBCapture.
    1. Under Releases on the right, click "Create a new release".
    2. Create a New Tag (ex. "V1.0").
    3. Confirm Target is "Main".
    4. Set the Title "Initial Release V1.0".
    5. Add Description "Initial release V1.0 of Oracle DB Capture".
    6. Upload "ODBCapture_v1.0.zip".
    7. Check "Create a discussion for this release.
    8. Set discussion category to "Announcements".
    9. Click "Publish Release".

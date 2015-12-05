Welcome to the OpenFiles wiki!



## IMPORTANT NOTICE - How to upgrade from OpenDocument?
The first version was called OpenDocument until somebody pointed out that this gave some confusion due to the fact that an old Dnn Document solution was called the same.

Follow this procedure to upgrade successfully to OpenFiles v2.0

1. Upgrade to OpenDocument 1.1
2. Uninstall OpenDocument 1.1 (with Delete Files)
3. Install OpenFiles 2.0
4. Manually delete ~\app_data\OpenDocument
5. Find/Replace "OpenDocument" by "OpenFiles"  ('whole word') in all your templates, json and js files



# TIPS
## Customize OpenFiles
You can copy following files to ~/Portals/<portal>/OpenFiles/ to customize them

* schema.json
* options.json
* images-schema.json
* images-options.json

## Log4Net
You might want to add this to your DotNetNuke.log4net.config file (just above the log4net closing tag )

    <logger name="OpenFiles">
      <level value="Info"/>
    </logger>
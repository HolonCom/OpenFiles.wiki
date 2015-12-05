Welcome to the OpenFiles wiki!



## IMPORTANT NOTICE - How to upgrade from OpenDocument?
The first version was called OpenDocument until somebody pointed out that this gave some confusion due to an old Dnn Document solution that was called that way.

1. Upgrade to OpenDocument 1.1
2. Uninstall OpenDocument 1.1 (with Delete Files)
3. Install OpenFiles 1.2
4. Manually delete ~\app_data\OpenDocument
5. Find/Replace "OpenDocument" by "OpenFiles"  ('whole word') in all your templates, json and js files



## TIP
### Log4Net
you might want to add this to your DotNetNuke.log4net.config file (just above the log4net closing tag )

    <logger name="OpenFiles">
      <level value="Info"/>
    </logger>

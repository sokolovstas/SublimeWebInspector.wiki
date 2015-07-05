# Mysterious Errors

### Issue
Error loading syntax file "Packages/Web Inspector/swi_stack.tmLanguage": Unable to open Packages/Web Inspector/swi_stack.tmLanguage

### Resolution
This is because you removed the plugin directly. Go delete "C:\Users\USER\AppData\Local\Sublime Text 3\Cache\SublimeWebInspector"
You may also need to delete or edit "C:\Users\USER\AppData\Roaming\Sublime Text 3\Local\Session.sublime_session"
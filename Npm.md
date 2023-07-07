<h1> Linking shared npm library code base to consuming project </h1>
 From the shared library (@ds/notification) perform a build, and post build enter "npm link".  need to do this once
 In the consuming application as it has reference of a version already so uninstall, "npm uninstall @ds/notification"
 In the consuming application, "npm link <libraryName". eg: npm link @ds/notification@0.0.46
 The library name can be found out by typing in "npm ls --global"


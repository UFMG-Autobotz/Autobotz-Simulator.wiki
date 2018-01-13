# Frequently Asked Questions:

> Why am i getting 
> `"Failed to load plugin lib_pid_control_plugin.so: lib_<name>_plugin.so: cannot open shared object file: No such file or directory"` when I open gazebo?

This error appears when Gazebo doesn't find the binaries of the plugin. This may happen due to the following reasons:

* You forgot to compile the plugin:
  * run `script/compile <plugin-name>` or just `script/compile` to compile all plugins.

* The name of the plugin is wrong:
  * if after compiling the plugin the error persists, your `.world` file may be looking for the wrong file;
  * to check it, go to the plugin directory and look inside the lib subdirectory for a file called lib_\<name\>_plugin.so;
     * if there is no `.so` file, the plugin wasn't compiled, look for errors on the `compile` script;
     * if there is a file with a diferent name, find where the `lib_<name>_plugin.so` is beeing added inside of the `.world` file and replace it for the correct name.

If none of these work, ask the person who did the world you're trying to open and/or the plugin giving the error for help.

---

> Why am i getting `[Err] [Scene.cc:2927] Light [sun] not found. Use topic ~/factory/light to spawn a new light.`  when I open gazebo?

This is a [Gazebo bug](https://bitbucket.org/osrf/gazebo/issues/1778/internal-functions-misusing-light-topics). We are not sure of why and when it happens but Gazebo eventually creates a new light so it doesn't interfere with the simulations.

---

> Why am i getting `Warning [parser.cc:437] Converting a deprecated SDF source[data-string].` when I open gazebo?

This is also a [Gazebo bug](https://bitbucket.org/osrf/gazebo/issues/2202/gazebo7-visualplugins-are-deprecated) already corrected on newer versions of the simulator. It happens when we use a visual plugin. You can ignore this warning since it doesn't cause any problem.

---

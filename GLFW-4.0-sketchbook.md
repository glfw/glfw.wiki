**This is not a design document.**

- Rename joystick to controller
- Enumerable controller objects
- Controller connection callback (mirror monitor callback)
- Context objects
- Replace character callbacks with text callback
- Put major version number in shared/dynamic library name
- Replace `glfwGetWindowAttrib` with accessors for run-time attributes
- Possible adaption to positioning-less Wayland
- Cleanup of float vs. double
- Cleanup of signed vs. unsigned
- Removal of `GLFW_CURSOR_HIDDEN`
- Change OS X prefix to `OSX`
- Separate video mode from window
- Remove auto-iconification
- Revert to map monitors to CRTCs unless major legacy Oculus clones appear
- Remove window parameter of clipboard functions
- Make `GLFW_DONT_CARE` default for context version hints
- Replace empty events with custom events that carry a pointer

# Initialization
You only have to call `init_dix()` with no arguments. It will take care of setting up terminal and buffer for it.
Return status of `OK` means you're good to go.

# Deinitialization
This can be important if your app was run from terminal so it can be brought back to it's previous state. For that you just have to call `deinit_dix()`.

# Controlling screen
You have few functions available to perform basic operation on the terminal screen:
* **resizing** with `set_screen_size(UINT, UINT)` to which you supply width and height
* **setting title** with `set_screen_title(WCHAR*)` to which you provide widechar string with title. Reference to string is not kept, therefore you are free to free it afterwards(heh).
* **changing cursor position** with `set_cursor_position(UINT, UINT)` to which you provide x and y coordinates which fit between <0; width/height)
* **attaching/detaching view** that will be rendered by screen with `attach_to_screen(view_t*)`. That function returns pointer to previously attached view. Passing NULL will detach current view.

# Managing views
All views have common functionality that is extended. For use of particular view refer to it's documentation. All views can be: 
* **Created** using function provided by the view's module.
* **Destroyed** using `destroy_view(view_t*)`. View's cleanup logic will be called internally and unless dev fucked up, it should do the job.
* **Moved around** either in absolute or relative to current position manner. For that you have `view_set_pos(view_t*,UINT,UINT)` and `view_set_pos_relative(view_t*,int,int)` functions.
* **Resized** using `view_set_size(view_t*,UINT,UINT)`.
* **Rendered** if it's attached to screen or one of it's parents. Use `render(view_t*)` to do just that. Argument can either be a `SCREEN` or pointer to a view. In first case view only provided view will be rendered. In other one everything that is on the screen will be rendered.

For creating own modules/views refer to wiki page that does not yet exist. 
Dix is by default equipped with `frame`, `text` and `buffer` modules.
[Welcome to the emscripten wiki!
](https://github.com/barionleg/emscripten/wiki/)

https://barionleg.github.io/emscripten/test/third_party/poppler/glib/reference/html/index.html

![image](https://github.com/user-attachments/assets/6f9127fb-9bb5-4fd6-a6aa-f60b5cd02a29)


We saw that Emscripten uses WASI APIs as much as possible to avoid unnecessary API differences. Are there any necessary ones? 

###  [Necessary API differences](https://v8.dev/blog/emscripten-standalone-wasm#necessary-api-differences)


# ISSUE ["Cannot set timing mode for main loop" & "You should use 0 for the frame rate in emscripten_set_main_loop"
 #7100](https://github.com/emscripten-core/emscripten/issues/7100)

# probably FIX 

tested [here](https://github.com/barionleg/TimedPetriNetEditor/blob/master/TimedPetriNetEditor.js)




````

#include <SDL2/SDL.h>
#include <emscripten.h>

void iterate()
{
    // Here I have some code animating a sprite
}

int main(int, char**)
{
    SDL_Init( SDL_INIT_VIDEO ); // I have this call, I guess it makes no difference

    emscripten_set_main_loop(iterate, 0, 1); // moved before creating window and renderer

    auto pwindow = SDL_CreateWindow
    (
        "Test",
        SDL_WINDOWPOS_UNDEFINED,
        SDL_WINDOWPOS_UNDEFINED,
        640,
        480,
        SDL_WINDOW_RESIZABLE
    );

    auto prenderer = SDL_CreateRenderer
    (
        pwindow,
        -1,
        0
    );
    
   return 0;
}

````


# error bellow  here (https://barionleg.github.io/TimedPetriNetEditor/)

<img width="354" height="288" alt="image" src="https://github.com/user-attachments/assets/05288893-875c-4850-a9a5-c3e1914ec2a6" />



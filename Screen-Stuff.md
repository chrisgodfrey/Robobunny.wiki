A computer screen has a finite number of physical pixels, also known as its 'maximum' resolution. Screens can display at lower resolutions thanks to software. The software combines physical pixels to fit the same aspect ratio of the physical screen. If a screen is displaying at a ratio of 1:1 'real' pixels vs 'software' pixels, it can be said to be running at it's native resolution, i.e. the smallest pixels it can display.

Unity uses a 'camera' object to decide what will be displayed on the screen when the game is played. The camera has different settings that allow the developer to control how the camera behaves. Perspective mode is used for 3D games - it will present the slanted angles of the Z plane like in a first person shooter game. Orthographic mode is for 2D games - it will not scale the view along the Z plane, everything is rendered 'flat', like in a platform game.

The camera is Unity has a Transform that decides where the camera is positioned, and a Size that determines the viewport that will be rendered on the physical display screen.

Resolution scaling
Unity always scales by height. 
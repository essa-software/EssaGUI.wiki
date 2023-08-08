This tutorial will help you create your first app in EssaGUI.

We will use CMake to setup build:

### `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.19)
project(HelloWorld)

include(FetchContent)
FetchContent_Declare(Essa
    GIT_REPOSITORY https://github.com/essa-software/EssaGUI.git
    # As EssaGUI is not stable, we recommend sticking to some commit
    GIT_TAG fb900d94082450af056a0685bd22703795c8f015
    OVERRIDE_FIND_PACKAGE
)
FetchContent_MakeAvailable(Essa)

essa_executable(hello-world
    LIBS
    Essa::GUI

    SOURCES
    src/main.cpp
)
essa_resources(hello-world assets)
target_include_directories(hello-world PUBLIC ${Essa_SOURCE_DIR})
```

EssaGUI uses a custom markup language for layout, called EML.

### `assets/layouts/Main.eml`

```cpp
@Container {
    layout: @VerticalBoxLayout {
        spacing: 10
        padding: 10
    }

    @Textfield {
        content: "Hello World!"
    }
    @TextButton close {
        content: "Close!"
    }
}
```

**Also remember to add an empty `assets/.essaguiresources` so that the assets directory is detected.**

The last file to add is this simple code:

### `src/main.cpp`

```cpp
#include <Essa/GUI/Application.hpp>
#include <Essa/GUI/Widgets/Container.hpp>
#include <Essa/GUI/Widgets/TextButton.hpp>

int main() {
    // Create App object - it will be accessible globally
    GUI::Application app;

    // Open a system window
    auto& window = app.create_host_window({200, 100}, "Hello World");
    window.center_on_screen();

    // Create main widget
    auto& container = window.set_main_widget<GUI::Container>();

    // Load layout from EML file
    if (!container.load_from_eml_resource(app.resource_manager().require<EML::EMLResource>("HelloWorld.eml"))){
        return 1;
    }

    // Add behavior
    auto& button = container.find<GUI::TextButton>("close");
    button.on_click = [&]() {
        app.quit();
    };

    // Run main loop!
    app.run();
}
```

After running

```sh
mkdir build
cd build
cmake .. -GNinja -DCMAKE_BUILD_TYPE=Debug
ninja
```

you will get:

![hello-world](https://github.com/essa-software/EssaGUI/assets/42967349/2361b783-64b5-45bd-8790-5b191a67d975)


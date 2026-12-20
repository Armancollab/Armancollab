<p align="center">
  <img src="./assets/ItachiUchiha.gif" alt="Itachi Uchiha" width="500" />
</p>

```cpp
#include <array>
#include <string_view>

struct Arman {
    static constexpr std::string_view os   = "Linux";
    static constexpr std::string_view fuel = "Monster Energy";

    static constexpr std::array<std::string_view, 4> languages{
        "Python", "TypeScript", "JavaScript", "C++ (loading...)"
    };

    static constexpr std::array<std::string_view, 6> interests{
        "AI agents", "Machine learning", "Cybersecurity",
        "Linux", "Automation", "Reverse engineering"
    };

    static constexpr std::string_view philosophy =
        "Build first. Optimize later.";

    void run() const {
        build();
        break_things();
        fix_things();
        ship_it();
    }

    // sleep() is currently unavailable
};
```

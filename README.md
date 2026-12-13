# lib_ImGui

Build and run the example:

```sh
cmake -S . -B build
cmake --build build
./build/main
```

## Button sizing

`Button` and `IconButton` treat positive dimensions as minimum sizes. When
both are positive, the button grows just enough to fit the visible label
and frame padding while keeping the requested aspect ratio.

```cpp
ImGui::Button("Save", ImVec2(100, 40)); // minimum 100 x 40, always 5:2
ImGui::Button("Apply", ImVec2(100, 0)); // minimum width, automatic height
ImGui::Button("Back", ImVec2(-1, 0));   // fill the row, automatic height
```

For custom drawing, multiply lengths designed at 20 px by `GetWidgetScale()`
once and use the same dimensions for hit testing.

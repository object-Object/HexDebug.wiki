## Setup

1. Install HexDebug and its dependencies like a normal Minecraft mod.
2. [Install VSCode](https://code.visualstudio.com/docs/editor/debugging) if you don't already have it.
   * Note: That's Visual Studio Code, not to be confused with Visual Studio, which is a completely different IDE.
3. Install the [Hex Casting extension](https://marketplace.visualstudio.com/items?itemName=object-Object.hex-casting) for VSCode.
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/135f8ad3-560c-4773-bc2d-bf4f72384cd6">
   </details>
4. In VSCode, open a folder that you want to use for debugging hexes.
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/fe19dae5-8c99-4946-9fd3-ec89c6fdbbf2">
   </details>
5. Within the folder you opened (**not** in a subfolder), create a folder called `.vscode`, then create a file within that folder called `launch.json`. Paste the following text into that file:
   ```json
   {
       "configurations": [
           {
               "type": "hexdebug",
               "request": "attach",
               "name": "HexDebug: Attach",
               "port": 4444,
               "stopOnEntry": true,
               "stopOnExit": false,
               "skipNonEvalFrames": true,
               "indentWidth": 4,
           },
       ],
   }
   ```
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/6874ae50-12a1-4547-b322-34ec10e09fa1">
   </details>

## Usage

1. In Minecraft, write a list of patterns to a focus, spellbook, or other iota-holding item.
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/af6886e2-7b72-4245-a934-ea2a1c5cedfb">
   </details>
2. Put the iota-holding item in one hand, then right-click with a debugger in the other hand to start debugging the contents of the item.
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/e4f14c64-ef7d-4e09-9086-74392de657da">
   </details>
3. In VSCode, with the same folder opened as before, open the Run and Debug tab in the sidebar.
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/a3756a8c-3fb7-4162-a893-aa308957bc35">
   </details>
4. Ensure `HexDebug: Attach` is selected in the dropdown menu in the top left, then click the green "Start Debugging" button to attach to the running debugger.
   <details>
   <summary><i>Example</i></summary>
   <img src="https://github.com/user-attachments/assets/f4e494f0-98dc-4126-a95c-2a8a70c97395">
   </details>

Note: You can also do these steps in the opposite order. VSCode can attach to HexDebug without an active debug session; you just need to be ingame (ie. it won't work on the title screen).

## Troubleshooting

### Port already in use

If something on your computer is already using port 4444, you can change the port used for debugging in HexDebug's mod settings, which can be configured ingame via the Mods menu, or via the config file in the game folder. Remember to also update the port in the `launch.json` file to match.
<details>
<summary><i>Example</i></summary>
<img src="https://github.com/user-attachments/assets/9ce478aa-8bfc-4bf1-8fd0-9ec7448dc281">
</details>

## Further reading

* [Debugging in Visual Studio Code](https://code.visualstudio.com/docs/editor/debugging)

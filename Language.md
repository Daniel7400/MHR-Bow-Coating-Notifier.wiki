As mentioned in the [FAQ](FAQ#7-can-i-change-the-text-or-translations), this mod loads the text it displays directly from language resource files (see [Question #4](FAQ#4-where-are-the-language-files-located) in the FAQ for their location).

As also mentioned in the FAQ, all of the included languages besides English were machine translated by Google Translate. You can find the full list of included languages below:
- en-US (English - US)
- de-DE (German)
- el-GR (Greek)
- es-MX (Spanish - Mexican)
- fr-FR (French)
- ja-JP (Japanese)
- ko-KR (Korean)
- pt-BR (Portuguese - Brazil)
- ru-RU (Russian)
- th-TH (Thai)
- vi-VN (Vietnamese)
- zh-CN (Chinese - Simplified)

***

### Modifying Language Files
Because of the way the language files are stored, and their format, they can be easily modified to change/customize.

1. To modify an existing language file, first open that file in some form of text editor (such as Notepad++ or VS Code).
2. Inside the file you will find a couple of important sections and values:
- **font**: The font type to use for this language. Since different languages require different symbols/glyphs to display, you may need to use a specific font that has support for those to get it to show properly in game. (See the resources below for more info about fonts)
- **unicode_glyph_ranges**: A collection of hex strings that represent ranges of Unicode glyphs to allow when displaying text. Even with a proper font loaded, you may need to look up specific Unicode glyph ranges for the font to display those characters properly. (See the resources below for more info about Unicode glyph ranges.
- **ui**: The section that contains all of the text that will be displayed in the REFramework UI mod menu. Changing any of these will result in changes to the text that is displayed in the REFramework UI mod menu.
- **notification**: The section that contains all of the text that will be displayed with the notifications themselves. Changing any of these will result in changes to the text that is displayed in the notifications.
3. Make the changes you want to make to the file and save.
4. Find a JSON validator online and copy the contents of your modified file and paste them into the validator. You need to verify the modifications still result in a valid JSON structure, otherwise the mod won't be able to read them.
5a. If you are already in-game when you made these changes, open the REFramework UI (default is pressing "Insert") and expand the **ScriptRunner** section and press the **Reset scripts** button.
![image](https://github.com/Daniel7400/MHR-Bow-Coating-Notifier/assets/8680338/2bc9baa1-8fa3-4bd4-8f5b-0cc179a2ff5d)
5b. If you did **NOT** already have the game running, all you need to do is launch the game and wait for the REFramework to initialize.

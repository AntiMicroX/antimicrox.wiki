### Introduction

antimicrox doesn't use the normal way of organizing Qt projects. Particularly, there is no .pro file. We need to manually extract the strings, translate them, and compile them for testing.

Below is an overview of the translation process:

1. In the .cpp source files, there are many strings, especially for the UI part. We want to translate them so that people can understand them easily. According to Qt, we need to use the `tr()` function to mark the strings out. This is done by developers so that translators don't need to worry about this.

2. We have so many source files, so the strings are scattered around. We want to have a central place for them so that we can translate them consistently. To do this, we use the `lupdate` command to extract the strings marked with `tr()` out of the source files, and put them into a single .ts file for each language. At this time, we want to keep the obsolete strings so that we can copy and paste them during translation.

3. Now we have a central place for the strings. We can use Qt Linguist to translate them. Qt Linguist has nice features such as suggestions and phrase book to make the translation more consistent. Upon saving the .ts file, Qt Linguist will write the translated strings back to the .ts file, as well as some metadata.

4. Now we have a problem. The translated .ts file is still in the human-readable text form, and antimicrox's binary executable does not like it. We need to use the `lrelease` command to "compile" the translated strings into a format that is recognizable by the application. The result is a .qm file. We can test this file with the binary executable.

5. After several rounds of translating in Qt Linguist, saving the .ts file, using lrelease to update the .qm file, and testing, we may be satisfied with the translation. At this time, we want to get rid of those obsolete strings to make the .ts file clean.

6. Finally, it's time to commit the translation changes. We only need to commit the .ts file since the .qm file will be generated automatically during antimicrox's installation.

### Preparation

As translators, we need to install Qt Linguist. It contains a GUI application for translation, as well as some command-line tools such as `lupdate` and `lrelease`. On Arch Linux, I can install it with ackage with QT tools.

Package containing linguist:

- `qt5-tools` - Arch.
- `qt5-tools-devel` - Solus
- `qttools5-dev-tools` - Debian/Ubuntu

You might need to look for similar packages or the official Qt installer on your distribution or platform. Both Qt 4 and Qt 5 should work with antimicrox.

### Workflow

#### Simpler way (only updating text in ts files)

1. Download repository `Green button CODE -> download ZIP`.
2. Open directory `share/antimicrox/translations`
3. Open selected file with QT Linguist.  
   You should see:  
   ![linguist](./imgs/qt-linguist.png)

In this program you should find all sentences marked with ❓ and translate them. After translating you should mark them with check mark ✅.  
During translation you should focus firstly in views linked with GUI (not with code) elements like this:

![gui](./imgs/qt-linguist-gui-element.png)

You should see some kind of window on the right side.

4. Submit updated `.ts` file (either send it in comment in GitHub issue or as a Pull Request to repository).

#### Advanced way (with updating and building antimicrox for testing purposes)

Take Simplified Chinese translation (zh_CN) on Linux as an example. Choose the language file according to your language. Please let us know if you want to add a new language.

Suppose that we are under the **project root folder** at the beginning of **each step**.

1. Build antimicrox first. Skip this step if you have already done this:

   ```
   mkdir build
   cd build
   cmake ..
   make
   cd ..
   ```

2. Update the .ts file, but keep the obsolete strings:

   ```
   lupdate src/ -ts share/antimicrox/translations/antimicrox_zh_CN.ts
   ```

3. Open the .ts file in the previous step with Qt Linguist. Translate the strings. The references section below has some information on how to use Qt Linguist. Save the .ts file when finished.

4. "Compile" the .ts file:

   ```
   lrelease share/antimicrox/translations/antimicrox_zh_CN.ts -qm build/share/antimicrox/translation/antimicrox_zh_CN.qm
   ```

5. Test the translation with the binary executable:

   ```
   build/bin/antimicrox
   ```

6. Repeat Step 3 to 5 until you are satisfied with the translation.

7. Update the .ts file again to get rid of the obsolete strings:

   ```
   lupdate src/ -ts share/antimicrox/translations/antimicrox_zh_CN.ts -no-obsolete
   ```

8. Commit the changes in the .ts file. Make a pull request.

9. You might want to reinstall antimicrox so that your installed version has the latest translation. Or you can put the generated .qm file to your local installation folder. Mine is at `/usr/local/share/antimicrox/translations/antimicrox_zh_CN.qm`.

### References

[Qt Linguist Manual](http://doc.qt.io/qt-5/qtlinguist-index.html)

Note

If a red exclamation mark appears in the translation field, it means that your translation does not end with the same sign as the original content. Try to place commas or dots in appropriate places and often save your progress.

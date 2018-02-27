This page will provide a common instruction-set along with screenshots to help you build **APK Studio** from source code. These steps & screenshots were recorded on **KDE** *Linux* distribution. However, not much of these will differ for any other [Qt](http://doc.qt.io/qt-5/supported-platforms.html) supported platform.

1. First off if you do not have Qt 5 installed on your PC, let's go download it from [here](http://www.qt.io/download-open-source/#section-2) and then **Install** it.

2. Clone the source code from [Github](https://github.com/vaibhavpandeyvpz/apkstudio) repository as follows:
   ```shell
   git clone https://github.com/vaibhavpandeyvpz/apkstudio
   cd apkstudio
   # You may want to build a release, instead of development master
   git checkout -b test-release
   ```

3. Fire up **Qt Creator** and click on **Open Project** as shown below.

   ![Screenshot #1](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/1.png)

4. Navigate to the directory where you cloned [APK Studio](https://github.com/vaibhavpandeyvpz/apkstudio) and select **apkstudio.pro** file.

   ![Screenshot #2](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/2.png)

5. You can select your **Toolchain** (Kits) or leave them default. Change you build output folder (if needed) and click **Configure**.

   ![Screenshot #3](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/3.png)

6. Change you build configuration from **Debug** to **Release**.

   ![Screenshot #4](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/4.png)

7. From the **Main Menu**, navigate to *Tools* > *External* > *Linguist* > *Release Translations (lrelease)* to compile language file(s).

   ![Screenshot #5](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/5.png)

8. From the **Main Menu**, select to *Build* > *Build All*.

   ![Screenshot #6](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/6.png)

9. Wait for the compilation to complete. It will take 1-2 minutes on most PCs.

   ![Screenshot #7](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/7.png)

10. Click on **Run** from the *bottom*-*left* of the **Qt Creator** and [APK Studio](https://github.com/vaibhavpandeyvpz/apkstudio) should launch now.

    ![Screenshot #8](https://github.com/vaibhavpandeyvpz/apkstudio/raw/master/external/wiki/building/8.png)
*Instrucciones install openCV*
http://stackoverflow.com/questions/27406303/opencv-in-android-studio
http://blog.codeonion.com/2015/11/25/creating-a-new-opencv-project-in-android-studio/

1. bajar sdk [openCV](http://docs.opencv.org/2.4/doc/tutorials/introduction/android_binary_package/O4A_SDK.html)
2. import module - en Android studio. 
3. update project
4. actualizar gradle de opencv para que haga match a las versiones de API qu se tiene en el proyecto inicial
5. sdk 14, 19 - download (No es necesario solo en el caso en que no se cambie gradle.build)
6. copiar libs del sdk de opencv en sdk/native/libs y renombrar a jniLibs



----
Instalando Tesseract 
1. ndk https://developer.android.com/ndk/downloads/index.html
2. SET path con el NDK
3. Bajar el Tesseract del proyecto de github
4. Compilar el tess-two
5. Agregar el gradle al proyeto
6. Agregarlo como modulo al proyecto
   
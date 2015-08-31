Welcome to the admobadapter wiki!

# Troubleshooting:

**1. After adding  admobadapter lib to my project I started to get the error **
` Error:Gradle: Execution failed for task ':packageAllDebugClassesForMultiDex'.`
 `java.util.zip.ZipException: duplicate entry: com/google/android/gms/internal/zziw.class`

The reason is that you probably have two dependencies on com.google.android.gms library. Please try to add the following strings to your **build.gradle** in your main executable module (not the root one):

`configurations {`
    `all*.exclude group: 'com.google.android.gms', module: 'play-services-ads'`
`}`

And also try to remove all the unused dependencies on **com.google.android.gms:play-services-ads** except the one in the admobadapter's **build.gradle**.
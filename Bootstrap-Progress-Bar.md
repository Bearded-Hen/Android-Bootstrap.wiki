###BootstrapProgressBar
See the [Sample Code](https://github.com/Bearded-Hen/Android-Bootstrap/blob/master/sample/src/main/java/com/fractalwrench/androidbootstrap/sample/BootstrapProgressBarExample.java).

This view displays progress in a bar, allowing integer values from 0-100.
   ```xml
<com.beardedhen.androidbootstrap.BootstrapProgressBar
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:animated="true"
    app:bootstrapBrand="warning"
    app:progress="78"
    app:striped="true"
    />
```

The color, progress, striping, and animation of updates can be controlled via attributes, as in the XML above. It is also possible to alter these values via setters on the View.

   ```java
BootstrapProgressBar bar = new BootstrapProgressBar(context);
bar.setProgress(99); // nearly there!
```

<img src="https://raw.github.com/Bearded-Hen/Android-Bootstrap/master/images/bootstrap_progress_bar.png" width="450" alt="BootstrapProgressBar">
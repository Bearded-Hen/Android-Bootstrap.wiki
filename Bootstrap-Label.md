###BootstrapLabel
See the [sample code](https://github.com/Bearded-Hen/Android-Bootstrap/blob/master/sample/src/main/java/com/fractalwrench/androidbootstrap/sample/BootstrapLabelExample.java).

This view displays _non-clickable_ text in a widget similar to the [BootstrapButton](https://github.com/Bearded-Hen/Android-Bootstrap/wiki/Bootstrap-Button).
   ```xml
<com.beardedhen.androidbootstrap.BootstrapLabel
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:bootstrapBrand="primary"
    app:bootstrapHeading="h3"
    app:roundedCorners="true"
    android:text="Bootstrap Label"
    />
```

Attributes allow the color, whether corners should be rounded, and the size of the element (H1-H6) to be defined, as in the XML above. Setters are also available on the view class.

   ```java
BootstrapLabel label = new BootstrapLabel(context);
label.setRounded(true);
```

<img src="https://raw.github.com/Bearded-Hen/Android-Bootstrap/master/images/bootstrap_label.png" width="450" alt="BootstrapLabel">
###BootstrapThumbnail

See the [sample code](https://github.com/Bearded-Hen/Android-Bootstrap/blob/master/sample/src/main/java/com/fractalwrench/androidbootstrap/sample/BootstrapThumbnailExample.java). This ImageView displays images in a rectangle, whose edges are themed with BootstrapBrand.

   ```xml
<com.beardedhen.androidbootstrap.BootstrapThumbnail
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:src="@drawable/my_drawable"
    app:bootstrapBrand="info"
    app:hasBorder="true"
    />
```

Whether the border is shown and its color are defined via the XML attributes, as above.  Setters are also available on the view class.

   ```java
BootstrapThumbnail thumbnail = new BootstrapThumbnail(context);
thumbnail.setImageResource(R.drawable.my_resource);
thumbnail.setBorderDisplayed(true);
```

<img src="https://raw.github.com/Bearded-Hen/Android-Bootstrap/master/images/bootstrap_thumbnail.png" width="450" alt="BootstrapThumbnail">
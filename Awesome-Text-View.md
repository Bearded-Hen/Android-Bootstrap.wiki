### AwesomeTextView
See the [Sample Code](https://github.com/Bearded-Hen/Android-Bootstrap/blob/master/sample/src/main/java/com/fractalwrench/androidbootstrap/sample/AwesomeTextViewExample.java).

This custom TextView displays glyph icons, with FontAwesome and Typicon fonts supported by default.

   ```xml
<com.beardedhen.androidbootstrap.AwesomeTextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:bootstrapBrand="success"
    app:fontAwesomeIcon="fa_android"
    app:typicon="ty_anchor"
    app:bootstrapText="Share on {fa_facebook} with a {fa_thumbs_o_up}"
    />
```

The color can be set using bootstrapBrand, as in the example above. Icons can be set using the **fontAwesomeIcon** attribute, **typicon**, or **bootstrapText** (when included in brackets). 

   ```java
AwesomeTextView AwesomeTextView = new AwesomeTextView(context);
AwesomeTextView.setMarkdownText("{fa_cloud}"); // show a cloud
```
<img src="https://raw.github.com/Bearded-Hen/Android-Bootstrap/master/images/awesome_text_view.png" width="450" alt="AwesomeTextView">
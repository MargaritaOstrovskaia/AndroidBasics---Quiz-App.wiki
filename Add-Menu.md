In folder `res` create new directory `menu`.
<br>In folder `menu` create new `Menu Resource File` and name it `main.xml`.</br>
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:id="@+id/action_start"
        android:icon="@drawable/ic_action_start_test"
        android:title="@string/btn_new_test"
        app:showAsAction="always"
        android:onClick="onClickNewTest"/>

</menu>
```

In your activity (QuizActivity) override 2 methods `onCreateOptionsMenu` and `onOptionsItemSelected`.
<br>In method `onCreate` add line `getSupportActionBar().setDisplayHomeAsUpEnabled(true)` if you want add back arrow in your menu.</br>
```java
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.main, menu);
        return super.onCreateOptionsMenu(menu);
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        if (item.getItemId() == android.R.id.home)
            this.finish();
        return super.onOptionsItemSelected(item);
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_quiz);

        getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        
        // your code
    }
```
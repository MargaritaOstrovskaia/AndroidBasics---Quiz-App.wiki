Create a xml layouts by right clicking on `res/layout -> New -> Layout Resource File` and name it `layout_custom_dialog.xml`
```xml
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:cardCornerRadius="8dp"
    app:cardElevation="8dp"
    app:contentPadding="8dp" >

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="8dp" >

        <TextView
            android:id="@+id/name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:textColor="#000000"
            android:textSize="16sp"
            android:text=""
            android:gravity="end"
            android:textStyle="bold" />

        <!-- Other views -->

    </LinearLayout>
</androidx.cardview.widget.CardView>
```

Call AlertDialog from your `MainActivity.java`
```java
        LayoutInflater inflater = getLayoutInflater();
        View alertLayout = inflater.inflate(R.layout.layout_custom_dialog, null);

        TextView name = alertLayout.findViewById(R.id.name);
        name.setText("First name");

        // other code with AlertDialog views

        new AlertDialog.Builder(this)
                .setView(alertLayout)
                .setPositiveButton("OK",null)
                .show();
```
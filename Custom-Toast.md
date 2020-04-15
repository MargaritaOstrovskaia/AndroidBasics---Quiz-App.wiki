Create a xml layouts by right clicking on `res/layout -> New -> Layout Resource File` and name it `custom_toast_layout.xml`
```xml
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/toast_layout_root"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:cardCornerRadius="8dp"
    app:cardElevation="8dp"
    app:contentPadding="8dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="8dp" >

        <TextView
            android:id="@+id/toast_name"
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

Call Toast from your `MainActivity.java`
```java
        LayoutInflater inflater = getLayoutInflater();
        View toastLayout = inflater.inflate(R.layout.custom_toast_layout,
                (ViewGroup) findViewById(R.id.toast_layout_root));

        TextView alName = toastLayout.findViewById(R.id.toast_name);
        alName.setText(String.format("%s %s", name, lastName));

        // other code with Toast views

        Toast toast = new Toast(this);
        toast.setView(toastLayout);
        toast.setDuration(Toast.LENGTH_LONG);
        toast.show();
```

Mine custom [Toast](https://github.com/MargaritaOstrovskaia/AndroidBasics---Quiz-App/blob/master/QuizApp/app/src/main/res/layout/custom_toast_layout.xml) and [Activity](https://github.com/MargaritaOstrovskaia/AndroidBasics---Quiz-App/blob/master/QuizApp/app/src/main/java/com/ostrov/quizapp/QuizActivity.java).
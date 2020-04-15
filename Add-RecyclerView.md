In activity (activity_quiz.xml) xml add view:
```xml
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rv"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```

Create item (item_quiz.xml) for `RecyclerView`:
```xml
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/cv"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_centerHorizontal="true"
    android:layout_marginTop="16dp"
    android:layout_marginBottom="16dp"
    android:layout_marginRight="32dp"
    android:layout_marginLeft="32dp"
    app:cardBackgroundColor="#FFF0EB"
    app:cardElevation="5dp"
    app:cardCornerRadius="5dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="12dp" >

        <TextView
            android:id="@+id/question_text_view"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Question"
            android:textColor="@android:color/black"
            android:textSize="16sp" />

        <RadioGroup
            android:id="@+id/rg"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp" >

            <RadioButton
                android:id="@+id/answer_a_button"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="A: " />

            <RadioButton
                android:id="@+id/answer_b_button"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="B: " />

            <RadioButton
                android:id="@+id/answer_c_button"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="C: " />

        </RadioGroup>
    </LinearLayout>
</androidx.cardview.widget.CardView>
```

In your activity (QuizActivity.java):
```java
        RecyclerView rv = findViewById(R.id.rv);
        LinearLayoutManager llm = new LinearLayoutManager(this);
        rv.setLayoutManager(llm);

        ArrayList<Question> questions = new ArrayList<>();
        RVAdapter adapter = new RVAdapter(questions, this);
        rv.setAdapter(adapter);
```

And you need to create adapter for RecyclerView: [mine here](https://github.com/MargaritaOstrovskaia/AndroidBasics---Quiz-App/blob/master/QuizApp/app/src/main/java/com/ostrov/quizapp/RVAdapter.java).

### Also, you can read simple examples here:
- [Getting Started With RecyclerView and CardView.](https://code.tutsplus.com/tutorials/getting-started-with-recyclerview-and-cardview-on-android--cms-23465)
- [Updating data in RecyclerView.](https://medium.com/@suragch/updating-data-in-an-android-recyclerview-842e56adbfd8)
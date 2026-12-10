# Ex.No: Application for Addition of Two Numbers (Android)

## AIM

To develop an Android application using XML and Java to perform the addition of two numbers entered by the user and display the result.

## PROCEDURE

1. Open Android Studio and create a new project.
2. Select Empty Views Activity and choose Java as the programming language.
3. Open the `activity_main.xml` file.
4. Design the user interface using two EditText fields, one Button and one TextView.
5. Open the `MainActivity.java` file.
6. Declare the required variables and initialize them using `findViewById()`.
7. Get two numbers from the user through EditText.
8. Perform addition using the `+` operator when the button is clicked.
9. Display the sum in the TextView.
10. Run the application and verify the output.

## PROGRAM

### 1. activity_main.xml

Location: `app → res → layout → activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Addition of Two Numbers"
        android:textSize="24sp"
        android:textStyle="bold"/>

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter First Number"
        android:inputType="numberDecimal|numberSigned"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Second Number"
        android:inputType="numberDecimal|numberSigned"/>

    <Button
        android:id="@+id/addBtn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ADD"/>

    <TextView
        android:id="@+id/result"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Result"
        android:textSize="22sp"
        android:layout_marginTop="20dp"/>

</LinearLayout>
```

### 2. MainActivity.java

Location: `app → java → your package name → MainActivity.java`

```java
package com.example.additionapp;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button addBtn;
    TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        addBtn = findViewById(R.id.addBtn);
        result = findViewById(R.id.result);

        addBtn.setOnClickListener(v -> {

            double a = Double.parseDouble(
                num1.getText().toString());

            double b = Double.parseDouble(
                num2.getText().toString());

            double sum = a + b;

            result.setText("Sum = " + sum);
        });
    }
}
```

## OUTPUT

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/769ee664-682c-4054-a8d9-4ac6305aeb6d" />


## RESULT

Thus, the Android application for addition of two numbers was successfully developed using XML for designing the user interface and Java for implementing the addition operation. The calculated sum was displayed successfully.

### Show Toast
```java
Toast.makeText(getActivity(), "This is my Toast message!",Toast.LENGTH_LONG).show();
```

### Edit Text

```xml
   <EditText
        android:id="@+id/first_name_et"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="First name"
        android:inputType="textPersonName"/>
```
```java
   //Init Edit Text
   EditText firstNameEt = (EditText)findViewById(R.id.first_name_et);

   String name = firstNameEt.getText().toString(); //Get relevant data and assign to String
```

### Text View

```xml
    <TextView
        android:id="@+id/name_tv"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:text="Hello World"
        android:textColor="#789121"
        android:textSize="40dp"/>
```
```java
   TextView helloTV = (TextView)findViewById(R.id.name_tv);
   
   //Set text
   helloTV.setText("This is a text view message");

   //Get text
   String val = helloTV.getText().toString();
```

### Image View

```xml
    <ImageView
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:src="@mipmap/ic_launcher"/>
```

### Button Click # 1
```xml
    <Button
        android:id="@+id/btn_one"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:text="Click Me"
        android:tag = "custom_info"
        android:onClick="openSecondActivity"
        />
```
```java
    public void openSecondActivity(View v){
        //Write your code here
    }
```
### Button Click #2

```xml
    <Button
        android:id="@+id/btn_one"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:text="Click Me"
        android:tag = "custom_info"
        />
```
```java
        Button btn = (Button) findViewById(R.id.btn_one); 
        btn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                 // String type = v.getTag().toString(); // (optional) to get tag info 
                //Write your code here
            }
        });
```



### Open Activity
```java
Intent i = new Intent(getApplicationContext(), SecondActivity.class);
String type = v.getTag().toString();
startActivity(i);
```
### Open Activity + Sending Data
```java
Intent i = new Intent(getApplicationContext(), SecondActivity.class);
String type = v.getTag().toString();
i.putExtra("name", "John Doe");
startActivity(i);
```
### Getting a Result from an Activity
```java
        Intent i = new Intent(this, SecondActivity.class);
        startActivityForResult(i, 1);
```
```java
       Intent returnIntent = new Intent();
       setResult(Activity.RESULT_CANCELED, returnIntent);
       finish();
```
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {

    if (requestCode == 1) {
        if(resultCode == Activity.RESULT_OK){
            String result=data.getStringExtra("result");
        }
        if (resultCode == Activity.RESULT_CANCELED) {
            //Write your code if there's no result
        }
    }
}
````

### Alert Dialog Box
```java
AlertDialog.Builder alert = new AlertDialog.Builder(BookProfileActivity.this);

alert.setTitle("Demo Title"); //Adding a title
alert.setMessage("This is a demo message"); //Adding a display message
alert.setIcon(android.R.drawable.bottom_bar); //Adding an icon to dialog box   

alert.setPositiveButton("Ok", new DialogInterface.OnClickListener() {
   @Override
   public void onClick(DialogInterface dialog, int which) {
       //Do your action here 
       dialog.dismiss();
   }
});

alert.setNegativeButton("No", new DialogInterface.OnClickListener() {
   @Override
   public void onClick(DialogInterface dialog, int which) {
      //Do your action here 
      dialog.dismiss();
   }
});

alert.show();
 
````


### Save Data
```java
SharedPreferences userDetails = context.getSharedPreferences("userdetails", MODE_PRIVATE);
Editor edit = userDetails.edit();
edit.putString("username", "John Doe");
edit.putString("password", "12345678");
edit.apply();
```

### Read saved data
```java
SharedPreferences pref = getApplicationContext().getSharedPreferences("user", 0);
        String userName = pref.getString("username", "");
        String password = pref.getString("password", "");
```

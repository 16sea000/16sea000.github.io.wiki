### Show Toast
```java
Toast.makeText(getActivity(), "This is my Toast message!",Toast.LENGTH_LONG).show();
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




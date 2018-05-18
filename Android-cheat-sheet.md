### Show Toast
```java
Toast.makeText(getActivity(), "This is my Toast message!",Toast.LENGTH_LONG).show();
```
### Button Click
```xml
    <Button
        android:id="@+id/btn_m_in"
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
        // do sth here
    }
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

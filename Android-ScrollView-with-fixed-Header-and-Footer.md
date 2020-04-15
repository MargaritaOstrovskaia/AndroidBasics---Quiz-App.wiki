1. Create `<RelativeLayout>` as a root element.
2. To create header and footer, create another two `<RelativeLayout>` within root element.
3. For header, add the attribute `android:layout_alignParentTop="true"`
<br>This keeps header always at the top.</br>
4. For footer, add the attribute `android:layout_alignParentBottom="true"`
<br>This keeps footer always at the bottom.</br>
5. For body content, first create `<ScrollView>` and within it, create your layout.
<br>In our example we have created <LinearLayout>.</br>
<br>To keep scroll view lower and upper limit within footer and header, we have to add attributes in ScrollView like</br>
<br>`android:layout_above="@+id/footer"`</br>
<br>`android:layout_below="@+id/header"`</br>
<br>To fill the view in the full screen, use the below attribute `android:fillViewport="true"`</br>

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout 
            xmlns:android="http://schemas.android.com/apk/res/android"
            xmlns:tools="http://schemas.android.com/tools"
	    xmlns:ads="http://schemas.android.com/apk/res-auto"
    	    android:layout_width="match_parent"
	    android:layout_height="match_parent" >

	    <RelativeLayout 
	            android:id="@+id/header"
		    android:layout_width="match_parent"
		    android:layout_height="wrap_content"
		    android:layout_alignParentTop="true" >
		    <TextView
		        android:id="@+id/header_text"
		        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
		        android:text="@string/header_msg" />
	    </RelativeLayout> 

	    <RelativeLayout 
	            android:id="@+id/footer"
		    android:layout_width="match_parent"
		    android:layout_height="wrap_content"
		    android:layout_alignParentBottom="true" >
		    <TextView
		        android:id="@+id/footer_text"
		        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
		        android:text="@string/footer_msg" />
	    </RelativeLayout>

	    <ScrollView 
		    android:id="@+id/scroll_view"
		    android:layout_width="match_parent"
		    android:layout_height="match_parent"
		    android:layout_above="@+id/footer"
		    android:layout_below="@+id/header"	
		    android:fillViewport="true" >  	  
			<LinearLayout
			    android:id="@+id/myLayout"
			    android:orientation="vertical"
			    android:layout_width="match_parent"
			    android:layout_height="wrap_content" 
			    android:fillViewport="true" >
			    <TextView
			        android:id="@+id/bodytext"
			        android:layout_width="match_parent"
		                android:layout_height="wrap_content"
			        android:text="@string/body_text" />
			</LinearLayout>
	    </ScrollView>

</RelativeLayout>  
```
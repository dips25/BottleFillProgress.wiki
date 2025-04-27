### Welcome to the CircularProgress wiki!

## Add it in your root settings.gradle at the end of repositories:

<code> ```dependencyResolutionManagement 
{ 
repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS) 
repositories {
 mavenCentral() 
 maven { url 'https://jitpack.io' } 
} 
} ```</code>

### Add the dependency

`dependencies {`
	        `implementation 'com.github.dips25:BottleFillProgress:v1.0-beta'`
	     `}`

### Use in XML(keep width/height wrap_content always)

 * `<com.anim.bottlefillanimationprogress.BottleProgress`
*         `android:layout_width="wrap_content"`
*         `android:layout_height="wrap_content"`
*         `app:layout_constraintTop_toTopOf="parent"`
*         `app:layout_constraintBottom_toBottomOf="parent"`
*         `app:layout_constraintStart_toStartOf="parent"`
*         `app:layout_constraintEnd_toEndOf="parent"`
*         `app:type="normal"`
*         `app:duration="1000"`
*         `app:waterColor="@android:color/holo_blue_bright"`
*         `android:id="@+id/bottle_progress"/>`


### Add in activity/fragment/dialog

 `bp = findViewById<BottleProgress>(R.id.bottle_progress)`

        `//set the colors(default blue)`
        `bp!!.setColors(intArrayOf(android.R.color.holo_purple`
            `,android.R.color.holo_red_dark`
            `,android.R.color.holo_green_light))`

### Start in onResume()

`override fun onResume() {`

        `super.onResume()`

        `//start when needed`
        `bp!!.startAnim()`
    `}`

### Always pause in onPause()/onStop()

`override fun onPause() {`

        `super.onPause()`

        `//stop when not needed(onPause())`
        `bp!!.stopAnim()`
    `}`

    `override fun onStop() {`

        `super.onStop()`

        `//stop when not needed(onStop)`
        `bp!!.stopAnim()`
    `}`

### Can start/stop on buton click also

`val button: Button = findViewById(R.id.button_click)`

        `button.setOnClickListener {`

            `bp!!.startAnim()`
        `}`

`val stopButton = findViewById<Button>(R.id.button_stop)`

  `stopButton.setOnClickListener {`

            `bp!!.stopAnim()`
        `}`

https://github.com/user-attachments/assets/e74bee87-fa95-4e5d-bbf7-08d97919f64e


https://github.com/user-attachments/assets/eed25d11-b3c8-41fc-bb3c-b0c457217783


https://github.com/user-attachments/assets/98b435a5-6732-4ff7-a045-929f73bf8395


https://github.com/user-attachments/assets/05ee3ed5-80fd-43c1-9e7c-551f5418c559


https://github.com/user-attachments/assets/03c6d4c1-1034-4e0f-824a-2ee974ea54fd


https://github.com/user-attachments/assets/10f0d90e-9aac-4fff-ac2f-9467d0b9cd24


https://github.com/user-attachments/assets/064623d4-1e2a-42e8-bc8f-8b7e59e30468


      




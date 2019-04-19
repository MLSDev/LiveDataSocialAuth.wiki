### Sign In
To log in with the Facebook account build a [FacebookAuth](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/FacebookAuth.kt) object and call the `signIn()` method. Observe the auth result with any [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner) instance. The `signIn()` method returns the [LiveData](https://developer.android.com/reference/androidx/lifecycle/LiveData.html) object with the [AuthResult](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/AuthResult.kt) value type

``` kotlin
FacebookAuth.Builder(this)
    .requestEmail()
    .requestProfile()
    .enableSmartLock()
    .build()
    .signIn()
    .observe(this, Observer { authResult ->
        if (it.isSuccess) {
            // Do your further stuff with the [authResult.account] here
        } else {
            // Handle the [authResult.exception] here 
        }
    })
```
Call the `enableSmartLock()` if you want to use [Smart Lock for Passwords on Android](https://developers.google.com/identity/smartlock-passwords/android/)
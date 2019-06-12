To get the current [Account](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/Account.kt) call the `getCurrentAccount()` method in the [SocialAuthManager](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/auth/SocialAuthManager.kt). This method returns the [LiveData](https://developer.android.com/reference/androidx/lifecycle/LiveData.html) with the [Account](https://github.com/MLSDev/LiveDataSocialAuth/blob/master/library/src/main/java/com/mlsdev/livedatasocialauth/library/common/Account.kt) value type.

``` kotlin
val socialAuthManager = SocialAuthManager(/* context */)

socialAuthManager.getCurrentAccount().observe(this, Observer { account ->
    // Do your stuff with the current account
})
```

`this` represents the [LifecycleOwner](https://developer.android.com/reference/android/arch/lifecycle/LifecycleOwner)
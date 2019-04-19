``` kotlin
SmartLock.Builder(WeakReference(this))
    .setAccountTypes(IdentityProviders.GOOGLE, IdentityProviders.FACEBOOK)
    .build()
    .requestCredentialAndAutoSignIn()
    .observe(this, Observer { authResult -> 
        if (it.isSuccess) {
            // 
        } else {
            // 
        }
})
```
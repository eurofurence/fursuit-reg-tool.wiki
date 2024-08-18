Laravel uses Guards to allow for multiple authentication sessions for one browser. For the POS System we have a machine guard and a machine-user guard.
The Machine Guard gets initiated via a special link, the Machine-User Guard gets authenticated via the username and their personal pin code.

# Get Machine from a Controller

```
// Facade
Auth::guard('machine')->user(); // returns App\Models\Machine

// Request Object
$request->user('machine'); // returns App\Models\Machine
```

# Get Machine User from a Controller

```
// Facade
Auth::guard('machine-user')->user(); // returns App\Models\User

// Request Object
$request->user('machine-user'); // returns App\Models\User
```


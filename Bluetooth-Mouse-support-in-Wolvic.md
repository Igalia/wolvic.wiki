## Introduction

In order to use a Bluetooth mouse in Wolvic to control the pointer we need the following things:

* Gathering data from the mouse
  * 2D position of the mouse
  * input events from the mouse
    * Scrolling
    * Buttons press
* Detect when the mouse is connected / disconnected
  * Explicit querying (start / resuming) and event handling
  * Disable / enabling the controller and handtracking based on the mouse state
* Implement a different look&feel for the pointer
* Transform the 2D data into a 3D quaternion

The preferred approach is to use the same native code that handles the controllers and handtracking.

## Gathering data from the mouse

In any Android device, once the Bluetooth peripheral is paired getting input data from the mouse is as easy as implementing these methods in the Activity:

```

@Override
    public boolean dispatchGenericMotionEvent(MotionEvent ev) {
        if (ev.isFromSource(InputDevice.SOURCE_CLASS_POINTER)) {
            switch (ev.getActionMasked()) {
                case MotionEvent.ACTION_HOVER_MOVE:
                    // Mouse movement
                    float x = ev.getX();
                    float y = ev.getY();
                    Log.d(LOGTAG, "Mouse Hover Move: x=" + x + ", y=" + y);
                    // Process the mouse coordinates here
                    break;
                case MotionEvent.ACTION_SCROLL:
                    // Mouse scroll wheel
                    float vscroll = ev.getAxisValue(MotionEvent.AXIS_VSCROLL);
                    float hscroll = ev.getAxisValue(MotionEvent.AXIS_HSCROLL);
                    Log.d(LOGTAG, "Mouse Scroll: vscroll=" + vscroll + ", hscroll=" + hscroll);
                    // Process scroll data here
                    break;
                // Add other generic motion event actions if needed
            }
        }
        return super.dispatchGenericMotionEvent(ev);
    }

    @Override
    public boolean dispatchTouchEvent(MotionEvent ev) {
        if (ev.isFromSource(InputDevice.SOURCE_CLASS_POINTER)) {
            switch (ev.getActionMasked()) {
                case MotionEvent.ACTION_DOWN:
                    // Mouse button down
                    Log.d(LOGTAG, "Mouse Button Down");
                    // Check which button was pressed using ev.getButtonState()
                    break;
                case MotionEvent.ACTION_UP:
                    // Mouse button up
                    Log.d(LOGTAG, "Mouse Button Up");
                    break;
                case MotionEvent.ACTION_MOVE:
                    // Mouse movement while a button is pressed (dragging)
                    float x = ev.getX();
                    float y = ev.getY();
                    Log.d(LOGTAG, "Mouse Drag Move: x=" + x + ", y=" + y);
                    break;
                // Add other touch event actions if needed
            }
        }
        return super.dispatchTouchEvent(ev);
    }
```

The input events from the mouse are also detected by EventLoop implemented in the ```native-lib.cpp``` as we can see in the logs:

```
26861-26983 threaded_app             V  New input event: type=2
26861-26983 threaded_app             V  New input event: type=2
26861-26983 threaded_app             V  New input event: type=2
```

These would be enough to gather 2D position and scrolling data. We would need to transform these daa into a 3D quaternion, but this is going to be explained later.

### Hittesting

I haven't gone too fat on this yet, but as far as I understand, we would just need emulate the controller trigger, in the same way we do in VisionGlass; just calling the ```touchEvent``` through the native API would lead to the generic Controllers logic in the native code.

Is in this native code where the hittesting logic is being implemented for both, controllers and Handtracking, and it seems natural to follow the same approach for the Bluetooth Mouse hittesting.


## Monitoring Bluetooth devices connection 

The idea is to emulate as much as possible Meta's behavior regarding the interaction of external Bluetooth Mouse and the main input devices, Controllers and Handtracking. In Meta, whenever the Mouse is enabled, both the controllers and handtracking is disabled. If the user grabs the controller's trigger, they take over the control disabling the mouse; once the mouse is moved, it gets control back again, disabling both controllers and handtracking again. 

The natural way of monitoring Bluetooth devices connection would be through a BroadcastReceiver, as follows:

```
  private BroadcastReceiver mBluetoothReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            Log.d(LOGTAG, "Bluetooth receiver triggered: " + intent.getAction());
            BluetoothDevice device = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
            if (device == null) {
                Log.e(LOGTAG, "Bluetooth device is null");
                return;
            }
            if (!isHidDevice(device)) {
                Log.d(LOGTAG, "Bluetooth device is not a HID device: " + device.getName());
                return;
            }
            if (BluetoothDevice.ACTION_ACL_DISCONNECTED.equals(intent.getAction())) {
                handleBluetoothHidDeviceDisconnected(device);
            } else if (BluetoothDevice.ACTION_ACL_CONNECTED.equals(intent.getAction())) {
                handleBluetoothHidDeviceConnected(device);
            } else {
                Log.d(LOGTAG, "Bluetooth device action not recognized: " + intent.getAction());
            }
        }
    };
```

The ```isHidDevice``` function used to filter out unrelated BT devices is a bit tricky, as it's not that easy to identify the proper paired Mouse device if there are several pared Bluetooth devices already. As an example, this could be on possible implementation:

```
     private boolean isHidDevice(BluetoothDevice device) {
        Log.d(LOGTAG, "Checking if device is HID: " + device.getName());

        if (device.getBluetoothClass() != null) {
            BluetoothClass bluetoothClass = device.getBluetoothClass();
            Log.d(LOGTAG, "Bluetooth class: " + bluetoothClass.toString());
            int deviceClass = bluetoothClass.getDeviceClass();
            Log.d(LOGTAG, "Bluetooth device class: " + deviceClass);
            return bluetoothClass.doesClassMatch(BluetoothClass.PROFILE_HID)
                    && deviceClass == BluetoothClass.Device.PERIPHERAL_POINTING;
        } else {
            Log.d(LOGTAG, "Bluetooth device class is null");
        }
        return false;
    }
```

In order to be able to catch connected / disconnected messages from the system we need to register our broadcast receiver the following permissions should be declared in the app's Manifest:

```
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
```

However, in some Android versions (targetSdkVersion >= 31) it's required to ask for permission at runtime, in addition to declare it in the application's Manifest. The broadcast receiver registration **must** be done only after the user have granted runtime permissions:

```
    private void checkAndRequestBluetoothConnectPermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) { // Check for Android 12+
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.BLUETOOTH_CONNECT) == PackageManager.PERMISSION_GRANTED) {
                // Permission is already granted
                Log.d(LOGTAG, "BLUETOOTH_CONNECT permission already granted.");
                registerBluetoothReceiver();
            } else {
                // Permission is not granted, request it
                Log.d(LOGTAG, "Requesting BLUETOOTH_CONNECT permission.");
                requestPermission(null, Manifest.permission.BLUETOOTH_CONNECT, OriginatorType.APPLICATION, new WSession.PermissionDelegate.Callback() {
                    @Override
                    public void grant() {
                        registerBluetoothReceiver();
                    }

                    @Override
                    public void reject() {
                        Log.w(LOGTAG, "BLUETOOTH_CONNECT permission denied.");
                    }
                });
            }
        } else {
            // On older Android versions, BLUETOOTH and BLUETOOTH_ADMIN are sufficient
            Log.d(LOGTAG, "Running on Android version < 12. No runtime BLUETOOTH_CONNECT permission needed.");
            registerBluetoothReceiver(); // Register the receiver directly
        }
    }
````

It's possible to check in the general Android settings whether the app has granted runtime permissions or not. The app should appear listed in the **Nearby Devices** permission category, in the Application Permssions settings dialog.

The broadcast registration is very simple:

```
  private void registerBluetoothReceiver() {
        Log.d(LOGTAG, "Registering Bluetooth receiver");
        IntentFilter intentFilter = new IntentFilter();
        intentFilter.addAction(BluetoothDevice.ACTION_ACL_CONNECTED);
        intentFilter.addAction(BluetoothDevice.ACTION_ACL_DISCONNECTED);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            registerReceiver(mBluetoothReceiver, intentFilter, null, null, Context.RECEIVER_NOT_EXPORTED);
        } else {
            registerReceiver(mBluetoothReceiver, intentFilter, null, null);
        }
    }
```


The best time in the Wolvic's life-cycle to check for this permission would be perhaps at the end of the VRBRowserActivity::onCreate method, as it's currently done for the eye-tracking permission. It's very important to ensure that the broadcast receiver is unregistered properly; we usually do this in the VRBrowserActivity::onDestroy. 

It's important to notice that enabling / disabling the Bluetooth mouse may cause the main Activity to be **recreated**. This implies that the _onDestroy_ and _onCreate_ methods are going to be called again. This makes the broadcast receiver to be unregistered and registered again, perhaps in the middle of the _BluetoothDevice.ACTION_ACL_CONNECTED_ broadcast message being sent. This could cause that our app misses the event, being unware of a change in the device's status. In order to avoid, or mitigate, this problem we should declare the following in the application's Manifest:

```
 <activity
    <
    ... 
    android:configChanges="keyboard|keyboardHidden|navigation|orientation|screenSize|screenLayout|smallestScreenSize"
    ...
    />
 </activity>     
```

Additionally, it might be convenient to implement the ```onConfigurationChanged``` method in order to react under this kind of _configuration_ changes:

```
@Override
public void onConfigurationChanged(Configuration newConfig) {
    super.onConfigurationChanged(newConfig);
    Log.d(LOGTAG, "Configuration changed: " + newConfig.toString());
}
```

### Alternate approach

Detecting when a specific Bluetooth mouse is enabled or disabled under a scenario where multiple BT devices can be paired in the system could be problematic. An alternate approach would be to ask the user explicitly to select one among the list of paired devices. In order to do this we would need a new item in the Wolvic setting dialog to enable the external Bluetooth peripheral as the main input source. 

```
public static Set<BluetoothDevice> getPairedBluetoothDevices(Context context) {
        BluetoothAdapter bluetoothAdapter = getBluetoothAdapter(context);

        if (!isBluetoothAvailableAndEnabled(bluetoothAdapter)) {
            Log.w(LOGTAG, "Bluetooth is not available or enabled.");
            return null;
        }

        // Check for BLUETOOTH_CONNECT permission on Android 12+
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            if (ContextCompat.checkSelfPermission(context, Manifest.permission.BLUETOOTH_CONNECT) != PackageManager.PERMISSION_GRANTED) {
                Log.w(LOGTAG, "BLUETOOTH_CONNECT permission not granted.");
                return null;
            }
        } else {
            // On older APIs, BLUETOOTH permission is generally sufficient and often granted at install time.
            // We might still want to check BLUETOOTH if needed, but BLUETOOTH_CONNECT is the key for newer APIs.
            if (ContextCompat.checkSelfPermission(context, Manifest.permission.BLUETOOTH) != PackageManager.PERMISSION_GRANTED) {
                 Log.w(LOGTAG, "BLUETOOTH permission not granted on older API.");
                 return null;
            }
        }

        try {
            // This call requires the necessary Bluetooth permissions
            return bluetoothAdapter.getBondedDevices();
        } catch (SecurityException e) {
            // This can happen if the permission check above was insufficient or missed
            Log.e(LOGTAG, "SecurityException while getting bonded devices: " + e.getMessage());
            return null;
        }
    }
```

A dialog with the available _BluetoothDevice_ instances will be presented to the user, who is the responsible to select the right one. It'd be possible to help the user to filter-out some unrelated BT devices, but in the end they are the ones who have to select the appropriated one.

```
private void showPairedDevicesDialog(Context context) {
        if (!checkBluetoothConnectionPermission()) {
            Log.w(LOGTAG, "BLUETOOTH_CONNECT permission not granted.");
            return;
        }

        Set<BluetoothDevice> pairedDevices = getPairedBluetoothDevices(context);

        if (pairedDevices == null || pairedDevices.isEmpty()) {
            Log.d(LOGTAG, "No paired devices found or Bluetooth not available.");
            return;
        }
         // Prepare data for the dialog list
        List<String> deviceNames = new ArrayList<>();
        List<BluetoothDevice> deviceList = new ArrayList<>();

        for (BluetoothDevice device : pairedDevices) {
            String deviceName = device.getName() != null ? device.getName() : "Unknown Device";
            deviceNames.add(deviceName + "\n" + device.getAddress()); // Display name and address
            deviceList.add(device); // Store the device object
        }

        // Convert the List<String> of names to a CharSequence array for the dialog
        CharSequence[] items = deviceNames.toArray(new CharSequence[0]);

        AlertDialog.Builder builder = new AlertDialog.Builder(context);
        builder.setTitle("Select a Bluetooth Device");

        builder.setItems(items, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                // 'which' is the index of the selected item in the list
                if (which >= 0 && which < deviceList.size()) {
                    BluetoothDevice selectedDevice = deviceList.get(which);
                    Log.d(LOGTAG, "Selected device: " + selectedDevice.getName() + " - " + selectedDevice.getAddress());
                }
            }
        });

        builder.setNegativeButton("Cancel", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int id) {
                dialog.dismiss();
            }
        });

        // Prevent dialog dismissal on outside touch or back button
        builder.setCancelable(false);

        AlertDialog dialog = builder.create();
        dialog.show();
    }
```

Then we can use the _BluetoothHidDevice_ Proxy to handle a specific Bluetooth Profile, given that the Mouse is considered a HID Device and monitor its connection states directly, instead of having to listen to generic broadcast messages. We can get the proxy we need by using the ServiceListener provided by the BluetoothProfile class: 

```
  private BluetoothHidDevice mBluetoothHidDevice;
    private BluetoothAdapter mBluetoothAdapter;

    private BluetoothProfile.ServiceListener mProfileServiceListener = new BluetoothProfile.ServiceListener() {
        @Override
        public void onServiceConnected(int profile, BluetoothProfile proxy) {
            if (profile == BluetoothProfile.HID_DEVICE) {
                mBluetoothHidDevice = (BluetoothHidDevice) proxy;
                Log.d(LOGTAG, "BluetoothHidDevice service connected.");
                // With the proxy we can check connection states
                // and potentially register callbacks for specific devices.
            }
        }

        @Override
        public void onServiceDisconnected(int profile) {
            if (profile == BluetoothProfile.HID_DEVICE) {
                mBluetoothHidDevice = null;
                Log.d(LOGTAG, "BluetoothHidDevice service disconnected.");
            }
        }
    };
```

In the onCreate() method of our main activity we can initialize the BluetoothHidDevice proxy, using the listener described above:

```
  @Override
    protected void onCreate(Bundle savedInstanceState) {
    
       ...
       
       // In the Activity's onCreate or when needed the HID service:
      mBluetoothAdapter = BluetoothAdapter.getDefaultAdapter(); // Or get via BluetoothManager
      if (mBluetoothAdapter != null) {
        // Requires BLUETOOTH permission on older APIs, BLUETOOTH_CONNECT on Android 12+
        // Ensure permission is granted before calling getProfileProxy
        if (checkBluetoothConnectPermission()) { // permission check method
             mBluetoothAdapter.getProfileProxy(this, mProfileServiceListener, BluetoothProfile.HID_DEVICE);
        } else {
             Log.w(LOGTAG, "BLUETOOTH_CONNECT permission not granted for getProfileProxy.");
             // Request permission
        }
      }
      
      
   }

```
    
We can use the proxy to query at any moment about the connection state of its associated device:

```
// Assuming mSelectedBluetoothDevice is the device the user selected
    if (mBluetoothHidDevice != null && mSelectedBluetoothDevice != null) {
        // Requires BLUETOOTH permission on older APIs, BLUETOOTH_CONNECT on Android 12+
        if (checkBluetoothConnectPermission()) { // permission check method
             int connectionState = mBluetoothHidDevice.getConnectionState(mSelectedBluetoothDevice);
             Log.d(LOGTAG, "Connection state for " + mSelectedBluetoothDevice.getAddress() + ": " + connectionState);

             if (connectionState == BluetoothProfile.STATE_CONNECTED) {
                 // Device is connected
             } else if (connectionState == BluetoothProfile.STATE_DISCONNECTED) {
                 // Device is disconnected
             }
             // Other states include STATE_CONNECTING, STATE_DISCONNECTING
        } else {
             Log.w(LOGTAG, "BLUETOOTH_CONNECT permission not granted for getConnectionState.");
        }
    }
```

Alternatively, we can use the proxy to monitor the specific device's connection state changes thanks to the _BluetoothHidDevice.Callback_ and the _BluetoothHidDevice.registerApp()_ method.



```
  private BluetoothHidDevice.Callback mHidDeviceCallback = new BluetoothHidDevice.Callback() {
        @Override
        public void onConnectionStateChanged(BluetoothDevice device, int state) {
            super.onConnectionStateChanged(device, state);
            Log.d(LOGTAG, "HID connection state changed for " + device.getAddress() + ": " + state);

            // Check if this is the device we are monitoring
            if (mSelectedBluetoothDevice != null && device.getAddress().equals(mSelectedBluetoothDevice.getAddress())) {
                if (state == BluetoothProfile.STATE_CONNECTED) {
                    Log.d(LOGTAG, "Selected HID device connected: " + device.getAddress());
                    handleBluetoothHidDeviceConnected(device);
                } else if (state == BluetoothProfile.STATE_DISCONNECTED) {
                    Log.d(LOGTAG, "Selected HID device disconnected: " + device.getAddress());
                    handleBluetoothHidDeviceDisconnected(device);
                }
            }
        }

        // Other callback methods it might be needed to override:
        // onAppStatusChanged, onReportReceived, onGetReport, onSetReport, onSetProtocol, onInterruptData, onVirtualCableDisconnect
    };

    // After getting the mBluetoothHidDevice proxy in onServiceConnected:
    if (mBluetoothHidDevice != null) {
        // Requires BLUETOOTH permission on older APIs, BLUETOOTH_CONNECT on Android 12+
        if (checkBluetoothConnectPermission()) { 
             // Register the callback. The handler specifies the thread the callback runs on.
             mBluetoothHidDevice.registerApp(null, null, null, new Handler(Looper.getMainLooper()), mHidDeviceCallback);
             Log.d(LOGTAG, "BluetoothHidDevice callback registered.");
        } else {
             Log.w(LOGTAG, "BLUETOOTH_CONNECT permission not granted for registerApp.");
        }
    }
```

Using **null** for the _appName_, _description_ and _QoS_ parameters in the _registerApp()_ method allows us to register our application as **HID Host** (connecting to a HID device lke a mouse or keyboard). The **BluetoothHidDevice** is primarily designed for applications that want to act as a HID Device (e.g., an app that makes the phone act as a Bluetooth keyboard); since we are interested in acting as a Host, we should pass null on those parameters. The key parameter is the _callback_, which is defined as a private field of our activity and is where we implement our **connection monitoring** logic.

### Disabling Controllers and Handtracking

This would be perhaps the most complex piece of the feature, since a new element is added to the current logic that handles the interaction between the controllers and handtracking. It's also platform dependent, since not all the platform support both input methods.

The most promising approach is to allow the DeviceDelegate to define a **new Controller instance** for the external mouse:

```
void
DeviceDelegateVisionGlass::SetControllerDelegate(ControllerDelegatePtr& aController) {
  m.controller = aController;
  m.controller->CreateController(kControllerIndex, kControllerIndex, "Vision Glass Controller");
  m.controller->SetEnabled(kControllerIndex, true);
  m.controller->SetTargetRayMode(kControllerIndex, device::TargetRayMode::TrackedPointer);
  m.controller->SetControllerType(kControllerIndex, device::VisionGlass);
  m.controller->SetMode(kControllerIndex, ControllerMode::Device);
  m.controller->SetAimEnabled(kControllerIndex, true);
  m.controller->SetCapabilityFlags(kControllerIndex, device::Orientation | device::PositionEmulated);

  m.controller->SetButtonCount(kControllerIndex, 1);
  m.controller->SetButtonState(kControllerIndex, ControllerDelegate::BUTTON_TRIGGER, device::kImmersiveButtonTrigger, false, false);

  // Create the External Mouse controller
  m.controller->CreateController(kControllerMouseIndex, kControllerMouseIndex, "Vision Glass Controller");
  m.controller->SetEnabled(kControllerMouseIndex, false);
  m.controller->SetTargetRayMode(kControllerMouseIndex, device::TargetRayMode::TrackedPointer);
  m.controller->SetControllerType(kControllerMouseIndex, device::VisionGlass);
  m.controller->SetMode(kControllerMouseIndex, ControllerMode::Device);
  m.controller->SetAimEnabled(kControllerMouseIndex, true);
  m.controller->SetCapabilityFlags(kControllerMouseIndex,
                                   device::Orientation | device::PositionEmulated);

  m.controller->SetButtonCount(kControllerMouseIndex, 1);
  m.controller->SetButtonState(kControllerMouseIndex, ControllerDelegate::BUTTON_TRIGGER,
                               device::kImmersiveButtonTrigger, false, false);

}
```

The new controller will be added to the list maintained by the ControllerDelegate, interface implemented in the ```ControllerContainer```class. We would need to change the DeviceDelegate implementations (eg, VisionGlassDeviceDelegate) to define a new class attribute that indicates the current **active controller**.


We can use this interface to engalbe / disable controllers on demand. In this case, we are going to define a new method in the _native-lib.cpp_ allow the Bluetooth logic implemented in the Java side to switch between the controllers:

```
NI_METHOD(void, enableExternalMouse)
(JNIEnv*, jobject) {
    if (!sAppContext || !sAppContext->mDevice)
        return;
    sAppContext->mDevice->EnableExternalMouse();
}

JNI_METHOD(void, disableExternalMouse)
(JNIEnv*, jobject) {
    if (!sAppContext || !sAppContext->mDevice)
        return;
    sAppContext->mDevice->DisableExternalMouse();
}
```



## New pointer look&feel 

The idea is that whenever the Bluetooh mouse is enabled, the pointer with a "dot-style" becomes more a traditional mouse-pointer like. The regular pointer is implemented in the Pointer.cpp and it's created in the **Load()** method:

```
 VRLayerQuadPtr layer = aDevice->CreateLayerQuad(36, 36, VRLayerQuad::SurfaceType::AndroidSurface);
  if (layer) {
    m.layer = layer;
    m.layer->SetTintColor(m.pointerColor);
    const float size = kOuterRadius *  2.0f;
    layer->SetWorldSize(size, size);
    layer->SetSurfaceChangedDelegate([](const VRLayer& aLayer, VRLayer::SurfaceChange aChange, const std::function<void()>& aCallback) {
       auto& quad = static_cast<const VRLayerQuad&>(aLayer);
       if (aChange == VRLayer::SurfaceChange::Create ||
           aChange == VRLayer::SurfaceChange::Invalidate) {
           auto pointerColor = quad.GetTintColor();
           // @FIXME: Move this to vrb::Color::toAndroidColor() eventually.
           int32_t color = ((int32_t) 0xFF << 24) |
                   ((int32_t) (255.0f * pointerColor.Red()) << 16) |
                   ((int32_t) (255.0f * pointerColor.Green()) << 8) |
                   ((int32_t) (255.0f * pointerColor.Blue()));
         VRBrowser::RenderPointerLayer(quad.GetSurface(), color, aCallback);
       }
    });
    vrb::CreationContextPtr create = m.context.lock();
    m.pointerScale->AddNode(VRLayerNode::Create(create, layer));
  } else {
    m.LoadGeometry();
  }
}
```

It has different codepath depending on whether it has Layers support or not. In case of the Layers codepath, it just creates a Quad layer and sets a specific **outer radius**. If layers it's not supported, the pointer is created in the **LoadGeomtry** method, where it's called to the _createCircle()_ method.

I think the simplest approach would be imitate what we did for the Splash Animation, which is implemented in the SplashAnimation.cpp. In that case, we create a Texture from an PNG file, which is then passed to the Layer, if it exists, via the **HandleLayerInitialized**. We can define a new PNG with the new look&feel for the pointer.

We can add 2 new fields to the _Pointer::State_ data structure; one _QuadPtr logo_ field, similar to the one we already have in the _SplashAnimation::State_ and another boolean or enumeration to determine the selected look&field

```
struct Pointer::State {
  vrb::CreationContextWeak context;
  vrb::TogglePtr root;
  VRLayerQuadPtr layer;
  vrb::TransformPtr transform;
  vrb::TransformPtr pointerScale;
  vrb::GeometryPtr geometry;
  WidgetPtr hitWidget;
  vrb::Color pointerColor;
 
  QuadPtr logo; 
  bool use_logo¡
 ...
 
 }
 ```

Finally we would need to declare a method to switch between the different look&feels, similar to the one we have to set the pointer color:

```
void
Pointer::SwitchToMousePointer() {
  if (!m.logo || m.use_logo)
      return;

  m.user_logo = true;
  if (m.layer) {
    m.layer->NotifySurfaceChanged(VRLayer::SurfaceChange::Invalidate, NULL);
  }
}

```

## Mouse 2D data management

The plan is to transform the 2D position data obtained from the Android's MotionEvent handing and create a 3D representation, adding also the right orientation to implement the hittesting on the Widgets.

This again will be a platform specific code, so probably future design iterations may propose a specialized design pattern and/or a dedicated Manager. For now we are going to show a prototype based on the Vision Wolvic app, which is simpler.

In the PlatformActivity class we have already the _fromSensorManagerToWorld()_ method to extract the data from the accelerometer and giroscope of the phone and generate a Quaternion with the right position and orientation. This will be combined with the Headset's data, provided by the Vision SDK. 

The initial approach would be to follow a similar approach and define a _fromMouseMovementToWordl()_ that receives a MotionEven instance and process the 2D data as described above. The following code excerpt could be useful as a basic example:

```
private float[] fromMouseMovementToWorld(MotionEvent ev) {
        assert(ev.getActionMasked() == MotionEvent.ACTION_HOVER_MOVE);

        float currentMouseX = ev.getX();
        float currentMouseY = ev.getY();
        if (mLastMouseX == -1 || mLastMouseY == -1) {
            // Initialize last position on the first event
            mLastMouseX = currentMouseX;
            mLastMouseY = currentMouseY;
            // Return the current sensor quaternion if this is the first event
            return mHeadOrientation;
        }

        float deltaX = currentMouseX - mLastMouseX;
        float deltaY = currentMouseY - mLastMouseY;
        mLastMouseX = currentMouseX;
        mLastMouseY = currentMouseY;

         // Calculate rotation angles from mouse deltas
        float yawAngle = deltaX * mMouseSensitivity;
        float pitchAngle = deltaY * mMouseSensitivity;

        // Consider here whether the angle is in degrees or radians
        float[] mouseYawQuaternion = quaternionFromAxisAngle(WORLD_UP_AXIS[0], WORLD_UP_AXIS[1], WORLD_UP_AXIS[2], yawAngle);
        float[] mousePitchQuaternion = quaternionFromAxisAngle(WORLD_RIGHT_AXIS[0], WORLD_RIGHT_AXIS[1], WORLD_RIGHT_AXIS[2], pitchAngle);

        // Combine quaternions: sensor * mouseYaw * mousePitch
        // The order might need adjustment based on the desired rotation behavior
        float[] combinedQuat = multiplyQuaternion(multiplyQuaternion(mHeadOrientation, mouseYawQuaternion), mousePitchQuaternion);

        return combinedQuat;
    }
```

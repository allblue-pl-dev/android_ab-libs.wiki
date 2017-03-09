
## Example

```java

public class MainActivity extends AppCompatActivity
{

    static public final int Request_EnableBluetooth     = 1;
    static public final int Request_SelectDevice        = 2;


    private BluetoothPrinter printer = null;
    private BluetoothDeviceInfo deviceInfo = null;

    private void test()
    {
        final MainActivity self = this;

        if (!Bluetooth.Enable(this, MainActivity.Request_EnableBluetooth,
                new Bluetooth.OnEnabled() {
            @Override
            public void onEnabled(Bluetooth.EnableResult result) {
                if (result == Bluetooth.EnableResult.NotSupported)
                    Toast.ShowMessage(self, "Bluetooth not supported.");
                else if (result == Bluetooth.EnableResult.Enabled)
                    self.test();

            }
                }))
            return;

        if (this.deviceInfo == null) {
            BluetoothDevicesActivity.Start(this, MainActivity.Request_SelectDevice,
                    new int[] { 1536 });
            return;
        }

        if (!this.deviceInfo.isPaired) {
            Toast.ShowMessage(this, "Parowanie...");
            Bluetooth.PairDevice(this, this.deviceInfo.device, "0000",
                    new Bluetooth.OnDevicePairedListener() {
                @Override
                public void onPaired(android.bluetooth.BluetoothDevice device) {
                    self.deviceInfo.isPaired = true;
                    self.test();
                }
            });
        }

        if (this.printer == null)
            this.printer = new BluetoothPrinter(this.deviceInfo.device);

        this.printer.connect(new BluetoothPrinter.OnConnectedListener() {
            @Override
            public void onConnected() {
                try {
                    printer.printImage(Images.GetBitmapFromAssets(self,
                            "images/leucate.jpg"), 368);
                } catch (IOException e) {
                    Log.d("MainActivity", "Cannot print image.", e);
                }
            }

            @Override
            public void onError(IOException e)
            {
                Log.d("MainActivity", "Printer error.", e);
            }
        });
    }


    /* Activity Overrides */
    @Override
    protected void onActivityResult(int request_code, int result_code, Intent data)
    {
        if (request_code == MainActivity.Request_EnableBluetooth) {
            if (result_code == RESULT_OK)
                this.test();

            return;
        } else if (request_code == MainActivity.Request_SelectDevice) {
            if (result_code == RESULT_OK) {
                this.deviceInfo = data.getParcelableExtra(
                        BluetoothDevicesActivity.Result_Device);
                this.test();
            }

            return;
        }

        super.onActivityResult(request_code, result_code, data);
    }

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        final MainActivity self = this;

        Button b = (Button)this.findViewById(R.id.activity_main_Button);
        b.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                self.test();
            }
        });
    }

    @Override
    protected void onDestroy()
    {
        if (this.printer != null)
            this.printer.disconnect();

        super.onDestroy();
    }

    @Override
    public void onRequestPermissionsResult(int request_code,
            @NonNull String[] permissions, @NonNull int[] grant_results)
    {
        if (request_code == MainActivity.Request_EnableBluetooth) {
            if (grant_results[0] == PackageManager.PERMISSION_GRANTED)
                this.printer_Set();

            return;
        }

        super.onRequestPermissionsResult(request_code, permissions, grant_results);
    }
}


```
package com.example.gyrocontroller;

import android.app.Activity;
import android.os.Bundle;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.widget.TextView;

public class MainActivity extends Activity implements SensorEventListener {
    private SensorManager manager;
    private Sensor gyro;
    private TextView display;

    @Override
    protected void onCreate(Bundle state) {
        super.onCreate(state);
        display = new TextView(this);
        display.setTextSize(22);
        display.setPadding(24, 24, 24, 24);
        setContentView(display);
        manager = (SensorManager) getSystemService(SENSOR_SERVICE);
        gyro = manager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
        display.setText(gyro == null ? "Gyroscope tidak tersedia" : "Menunggu sensor...");
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (gyro != null) manager.registerListener(this, gyro, SensorManager.SENSOR_DELAY_GAME);
    }

    @Override
    protected void onPause() {
        manager.unregisterListener(this);
        super.onPause();
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        display.setText(String.format(java.util.Locale.US,
            "Gyroscope\\nX: %.2f\\nY: %.2f\\nZ: %.2f",
            event.values[0], event.values[1], event.values[2]).replace("\\n", "\n"));
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) { }
}

<div align="center">

# Отчёт

</div>

<div align="center">

## Практическая работа №10

</div>

<div align="center">

## Использование аппаратных возможностей устройства. Разрешения, камера и сохранение фото

</div>

**Выполнил:**  
Ткачев Сергей Юрьевич  
**Курс:** 2  
**Группа:** ИНС-б-о-24-2  
**Направление:** ИПИНЖ (Институт перспективной инженерии)  
**Профиль:** Информационные системы и технологии  

---

### Цель работы

Изучить механизм работы с разрешениями в Android, научиться получать доступ к аппаратным возможностям устройства, реализовать предварительный просмотр камеры и сохранение фотографии во внешнее хранилище устройства.

---

### Ход работы

#### Задание 1: Создание проекта и подготовка зависимостей

1. Был открыт Android Studio и создан новый проект с шаблоном **Empty Views Activity**.
2. Проекту было дано имя `PW_10`.
3. В качестве языка программирования был выбран **Java**.
4. Package name проекта был задан как:

```text
com.ncfu.pw_10
```

5. Согласно варианту 5 необходимо реализовать приложение, которое открывает предварительный просмотр камеры и по нажатию кнопки сохраняет снимок во внешнее хранилище.
6. Для работы с камерой были добавлены зависимости библиотеки CameraX в файл `build.gradle.kts (Module :app)`.

#### Листинг 1. Содержимое файла `build.gradle.kts (Module :app)`

```kotlin
plugins {
    alias(libs.plugins.android.application)
}

android {
    namespace = "com.ncfu.pw_10"

    compileSdk {
        version = release(36) {
            minorApiLevel = 1
        }
    }

    defaultConfig {
        applicationId = "com.ncfu.pw_10"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
}

dependencies {
    implementation(libs.activity.ktx)
    implementation(libs.appcompat)
    implementation(libs.constraintlayout)
    implementation(libs.material)

    implementation("androidx.camera:camera-core:1.4.1")
    implementation("androidx.camera:camera-camera2:1.4.1")
    implementation("androidx.camera:camera-lifecycle:1.4.1")
    implementation("androidx.camera:camera-view:1.4.1")

    testImplementation(libs.junit)
    androidTestImplementation(libs.espresso.core)
    androidTestImplementation(libs.ext.junit)
}
```

---

#### Задание 2: Настройка разрешений в AndroidManifest.xml

1. В файл `AndroidManifest.xml` были добавлены разрешения, необходимые для работы с камерой.
2. Для доступа к камере было добавлено разрешение `CAMERA`.
3. Для работы с изображениями во внешнем хранилище были добавлены разрешения для разных версий Android.
4. Также был добавлен элемент `uses-feature`, который указывает, что приложение может использовать камеру устройства.

#### Листинг 2. Содержимое файла `AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.CAMERA" />

    <uses-permission
        android:name="android.permission.READ_MEDIA_IMAGES"
        tools:targetApi="33" />

    <uses-permission
        android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />

    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.PW_10">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>

</manifest>
```

<div align="center">

<img width="397" height="806" alt="Снимок экрана 2026-05-09 185439" src="https://github.com/user-attachments/assets/47d36dd6-cee4-42c4-8947-214a38ddf8e7" />

*Рисунок 1. Разрешения для камеры и доступа к изображениям в AndroidManifest.xml*

</div>

---

#### Задание 3: Создание интерфейса приложения

1. В файле `activity_main.xml` был создан интерфейс главного экрана приложения.
2. Для отображения изображения с камеры был добавлен компонент `PreviewView`.
3. Для создания снимка была добавлена кнопка **Сделать фото**.
4. Для отображения состояния приложения был добавлен `TextView`.

#### Листинг 3. Содержимое файла `activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <androidx.camera.view.PreviewView
        android:id="@+id/previewView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:layout_marginBottom="16dp" />

    <Button
        android:id="@+id/btnTakePhoto"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Сделать фото" />

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Ожидание разрешения камеры"
        android:textSize="16sp"
        android:gravity="center"
        android:layout_marginTop="12dp" />

</LinearLayout>
```

---

#### Задание 4: Запрос разрешения камеры во время выполнения

1. В `MainActivity.java` был реализован запрос разрешения камеры.
2. Для запроса разрешения использовался `ActivityResultLauncher`.
3. Если пользователь разрешает доступ к камере, запускается предварительный просмотр.
4. Если пользователь отклоняет разрешение, выводится сообщение о том, что для работы приложения необходимо разрешение камеры.

#### Листинг 4. Фрагмент кода запроса разрешения камеры

```java
private final ActivityResultLauncher<String> cameraPermissionLauncher =
        registerForActivityResult(new ActivityResultContracts.RequestPermission(), isGranted -> {
            if (isGranted) {
                tvStatus.setText("Разрешение получено. Камера запущена");
                startCamera();
            } else {
                tvStatus.setText("Разрешение камеры отклонено");
                Toast.makeText(this, "Для работы приложения нужно разрешение камеры", Toast.LENGTH_LONG).show();
            }
        });
```

```java
private void checkCameraPermission() {
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
            == PackageManager.PERMISSION_GRANTED) {
        tvStatus.setText("Разрешение получено. Камера запущена");
        startCamera();
    } else {
        tvStatus.setText("Запрос разрешения камеры");
        cameraPermissionLauncher.launch(Manifest.permission.CAMERA);
    }
}
```

<div align="center">

<img width="382" height="799" alt="Снимок экрана 2026-05-09 185542" src="https://github.com/user-attachments/assets/b21a29db-3318-4e63-a4b1-af1889078aa2" />

*Рисунок 2. Системный запрос разрешения камеры*

</div>

---

#### Задание 5: Реализация предварительного просмотра камеры

1. Для запуска камеры был использован класс `ProcessCameraProvider`.
2. Для отображения изображения с камеры был создан объект `Preview`.
3. В качестве источника вывода использовался `PreviewView`.
4. Для выбора камеры был использован `CameraSelector.DEFAULT_BACK_CAMERA`.
5. Камера была привязана к жизненному циклу Activity с помощью метода `bindToLifecycle()`.

#### Листинг 5. Фрагмент кода запуска камеры

```java
private void startCamera() {
    ListenableFuture<ProcessCameraProvider> cameraProviderFuture =
            ProcessCameraProvider.getInstance(this);

    cameraProviderFuture.addListener(() -> {
        try {
            ProcessCameraProvider cameraProvider = cameraProviderFuture.get();

            Preview preview = new Preview.Builder().build();
            preview.setSurfaceProvider(previewView.getSurfaceProvider());

            imageCapture = new ImageCapture.Builder()
                    .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                    .build();

            CameraSelector cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA;

            cameraProvider.unbindAll();

            cameraProvider.bindToLifecycle(
                    this,
                    cameraSelector,
                    preview,
                    imageCapture
            );

            tvStatus.setText("Камера готова к съёмке");

        } catch (Exception e) {
            tvStatus.setText("Ошибка запуска камеры");
            Toast.makeText(this, "Не удалось запустить камеру", Toast.LENGTH_SHORT).show();
        }
    }, ContextCompat.getMainExecutor(this));
}
```

<div align="center">

<img width="395" height="796" alt="Снимок экрана 2026-05-09 185615" src="https://github.com/user-attachments/assets/b22a0f5e-d466-4636-8cb9-d50b6dbe8da4" />

*Рисунок 3. Предварительный просмотр изображения с камеры*

</div>

---

#### Задание 6: Сохранение фотографии во внешнее хранилище

1. Для создания фотографии был использован класс `ImageCapture`.
2. При нажатии на кнопку **Сделать фото** вызывается метод `takePhoto()`.
3. Для имени файла используется текущая дата и время.
4. Для сохранения изображения был использован `MediaStore`.
5. Фотография сохраняется в папку `Pictures/PW_10`.
6. После успешного сохранения выводится сообщение `Фото сохранено`.

#### Листинг 6. Фрагмент кода сохранения фотографии

```java
private void takePhoto() {
    if (imageCapture == null) {
        Toast.makeText(this, "Камера ещё не готова", Toast.LENGTH_SHORT).show();
        return;
    }

    String fileName = "PW10_photo_" +
            new SimpleDateFormat("yyyyMMdd_HHmmss", Locale.getDefault())
                    .format(System.currentTimeMillis());

    ContentValues contentValues = new ContentValues();
    contentValues.put(MediaStore.MediaColumns.DISPLAY_NAME, fileName);
    contentValues.put(MediaStore.MediaColumns.MIME_TYPE, "image/jpeg");
    contentValues.put(MediaStore.Images.Media.RELATIVE_PATH, "Pictures/PW_10");

    ImageCapture.OutputFileOptions outputOptions =
            new ImageCapture.OutputFileOptions.Builder(
                    getContentResolver(),
                    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
                    contentValues
            ).build();

    imageCapture.takePicture(
            outputOptions,
            ContextCompat.getMainExecutor(this),
            new ImageCapture.OnImageSavedCallback() {
                @Override
                public void onImageSaved(ImageCapture.OutputFileResults outputFileResults) {
                    tvStatus.setText("Фото сохранено в Pictures/PW_10");
                    Toast.makeText(
                            MainActivity.this,
                            "Фото сохранено",
                            Toast.LENGTH_SHORT
                    ).show();
                }

                @Override
                public void onError(ImageCaptureException exception) {
                    tvStatus.setText("Ошибка сохранения фото");
                    Toast.makeText(
                            MainActivity.this,
                            "Не удалось сохранить фото",
                            Toast.LENGTH_SHORT
                    ).show();
                }
            }
    );
}
```

<div align="center">

<img width="1259" height="1020" alt="image" src="https://github.com/user-attachments/assets/c35dd791-f9ff-4fc0-9622-36cfd99ea3a9" />

*Рисунок 4. Успешное сохранение фотографии в Pictures/PW_10*

</div>

---

#### Задание 7: Полный код MainActivity.java

В файле `MainActivity.java` была реализована вся основная логика приложения: запрос разрешения, запуск камеры, предварительный просмотр и сохранение снимка.

#### Листинг 7. Код файла `MainActivity.java`

```java
package com.ncfu.pw_10;

import android.Manifest;
import android.content.ContentValues;
import android.content.pm.PackageManager;
import android.os.Bundle;
import android.provider.MediaStore;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;

import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;
import androidx.camera.core.CameraSelector;
import androidx.camera.core.ImageCapture;
import androidx.camera.core.ImageCaptureException;
import androidx.camera.core.Preview;
import androidx.camera.lifecycle.ProcessCameraProvider;
import androidx.camera.view.PreviewView;
import androidx.core.content.ContextCompat;

import com.google.common.util.concurrent.ListenableFuture;

import java.text.SimpleDateFormat;
import java.util.Locale;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class MainActivity extends AppCompatActivity {

    private PreviewView previewView;
    private TextView tvStatus;
    private Button btnTakePhoto;

    private ImageCapture imageCapture;
    private ExecutorService cameraExecutor;

    private final ActivityResultLauncher<String> cameraPermissionLauncher =
            registerForActivityResult(new ActivityResultContracts.RequestPermission(), isGranted -> {
                if (isGranted) {
                    tvStatus.setText("Разрешение получено. Камера запущена");
                    startCamera();
                } else {
                    tvStatus.setText("Разрешение камеры отклонено");
                    Toast.makeText(this, "Для работы приложения нужно разрешение камеры", Toast.LENGTH_LONG).show();
                }
            });

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        previewView = findViewById(R.id.previewView);
        tvStatus = findViewById(R.id.tvStatus);
        btnTakePhoto = findViewById(R.id.btnTakePhoto);

        cameraExecutor = Executors.newSingleThreadExecutor();

        btnTakePhoto.setOnClickListener(v -> takePhoto());

        checkCameraPermission();
    }

    private void checkCameraPermission() {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
                == PackageManager.PERMISSION_GRANTED) {
            tvStatus.setText("Разрешение получено. Камера запущена");
            startCamera();
        } else {
            tvStatus.setText("Запрос разрешения камеры");
            cameraPermissionLauncher.launch(Manifest.permission.CAMERA);
        }
    }

    private void startCamera() {
        ListenableFuture<ProcessCameraProvider> cameraProviderFuture =
                ProcessCameraProvider.getInstance(this);

        cameraProviderFuture.addListener(() -> {
            try {
                ProcessCameraProvider cameraProvider = cameraProviderFuture.get();

                Preview preview = new Preview.Builder().build();
                preview.setSurfaceProvider(previewView.getSurfaceProvider());

                imageCapture = new ImageCapture.Builder()
                        .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                        .build();

                CameraSelector cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA;

                cameraProvider.unbindAll();

                cameraProvider.bindToLifecycle(
                        this,
                        cameraSelector,
                        preview,
                        imageCapture
                );

                tvStatus.setText("Камера готова к съёмке");

            } catch (Exception e) {
                tvStatus.setText("Ошибка запуска камеры");
                Toast.makeText(this, "Не удалось запустить камеру", Toast.LENGTH_SHORT).show();
            }
        }, ContextCompat.getMainExecutor(this));
    }

    private void takePhoto() {
        if (imageCapture == null) {
            Toast.makeText(this, "Камера ещё не готова", Toast.LENGTH_SHORT).show();
            return;
        }

        String fileName = "PW10_photo_" +
                new SimpleDateFormat("yyyyMMdd_HHmmss", Locale.getDefault())
                        .format(System.currentTimeMillis());

        ContentValues contentValues = new ContentValues();
        contentValues.put(MediaStore.MediaColumns.DISPLAY_NAME, fileName);
        contentValues.put(MediaStore.MediaColumns.MIME_TYPE, "image/jpeg");
        contentValues.put(MediaStore.Images.Media.RELATIVE_PATH, "Pictures/PW_10");

        ImageCapture.OutputFileOptions outputOptions =
                new ImageCapture.OutputFileOptions.Builder(
                        getContentResolver(),
                        MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
                        contentValues
                ).build();

        imageCapture.takePicture(
                outputOptions,
                ContextCompat.getMainExecutor(this),
                new ImageCapture.OnImageSavedCallback() {
                    @Override
                    public void onImageSaved(ImageCapture.OutputFileResults outputFileResults) {
                        tvStatus.setText("Фото сохранено в Pictures/PW_10");
                        Toast.makeText(
                                MainActivity.this,
                                "Фото сохранено",
                                Toast.LENGTH_SHORT
                        ).show();
                    }

                    @Override
                    public void onError(ImageCaptureException exception) {
                        tvStatus.setText("Ошибка сохранения фото");
                        Toast.makeText(
                                MainActivity.this,
                                "Не удалось сохранить фото",
                                Toast.LENGTH_SHORT
                        ).show();
                    }
                }
        );
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        if (cameraExecutor != null) {
            cameraExecutor.shutdown();
        }
    }
}
```

<div align="center">

<img width="852" height="891" alt="image" src="https://github.com/user-attachments/assets/1e2cb66c-8cb6-49b3-b55a-69a8b618ab16" />

*Рисунок 5. Код MainActivity.java с реализацией CameraX и сохранения фотографии*

</div>

---

#### Задание 8: Тестирование приложения

1. Приложение было запущено на эмуляторе Pixel 6.
2. При первом запуске появилось системное окно запроса разрешения камеры.
3. После предоставления разрешения открылся предварительный просмотр камеры.
4. При нажатии на кнопку **Сделать фото** приложение сохранило снимок.
5. После сохранения фотографии на экране отобразился статус:

```text
Фото сохранено в Pictures/PW_10
```

---

### Вывод

В результате выполнения практической работы были изучены механизмы работы с аппаратными возможностями устройства в Android. Было реализовано приложение, которое запрашивает разрешение на использование камеры, запускает предварительный просмотр изображения и позволяет сохранить снимок во внешнее хранилище.

В ходе работы были использованы компоненты CameraX: `PreviewView`, `ProcessCameraProvider`, `Preview`, `ImageCapture` и `CameraSelector`. Для сохранения фотографии применялся `MediaStore`, благодаря чему изображение сохраняется в папку `Pictures/PW_10`.

Также были получены навыки работы с разрешениями во время выполнения приложения. Таким образом, цель практической работы была достигнута.

---

### Ответы на контрольные вопросы

1. **В чём разница между нормальными и опасными разрешениями? Приведите примеры.**

   **Нормальные разрешения** не дают доступ к конфиденциальным данным пользователя и обычно предоставляются автоматически. Примеры: `INTERNET`, `ACCESS_NETWORK_STATE`.

   **Опасные разрешения** дают доступ к личным данным или аппаратным возможностям устройства. Такие разрешения нужно запрашивать во время выполнения приложения. Примеры: `CAMERA`, `RECORD_AUDIO`, `READ_CONTACTS`, `ACCESS_FINE_LOCATION`.

---

2. **Как запросить опасное разрешение во время выполнения приложения? Опишите последовательность действий.**

   Сначала нужно проверить, выдано ли разрешение, с помощью `ContextCompat.checkSelfPermission()`.

   Если разрешение уже выдано, можно выполнять нужное действие. Если разрешения нет, его нужно запросить у пользователя.

   В данной работе запрос разрешения камеры был реализован с помощью `ActivityResultLauncher`:

   ```java
   private final ActivityResultLauncher<String> cameraPermissionLauncher =
           registerForActivityResult(new ActivityResultContracts.RequestPermission(), isGranted -> {
               if (isGranted) {
                   startCamera();
               } else {
                   Toast.makeText(this, "Разрешение отклонено", Toast.LENGTH_SHORT).show();
               }
           });
   ```

---

3. **Для чего нужен NotificationChannel в Android 8.0 и выше?**

   `NotificationChannel` нужен для работы с уведомлениями в Android 8.0 и выше. Он позволяет группировать уведомления и настраивать их поведение: звук, вибрацию, важность и отображение.

   Если приложение должно показывать уведомления на Android 8.0+, необходимо создать канал уведомлений. Без канала уведомления не будут отображаться.

---

4. **Как создать простое уведомление и отобразить его?**

   Для создания уведомления можно использовать `NotificationCompat.Builder`.

   Пример:

   ```java
   NotificationCompat.Builder builder = new NotificationCompat.Builder(this, "CHANNEL_ID")
           .setSmallIcon(android.R.drawable.ic_dialog_info)
           .setContentTitle("Заголовок")
           .setContentText("Текст уведомления")
           .setPriority(NotificationCompat.PRIORITY_DEFAULT);

   NotificationManagerCompat notificationManager = NotificationManagerCompat.from(this);
   notificationManager.notify(1, builder.build());
   ```

   На Android 8.0 и выше перед показом уведомления необходимо создать `NotificationChannel`.

---

5. **Какие методы класса Vibrator используются для создания вибрации? Как создать вибрацию с заданным паттерном?**

   Для работы с вибрацией используется класс `Vibrator`.

   Для Android 8.0 и выше применяется `VibrationEffect`:

   ```java
   Vibrator vibrator = (Vibrator) getSystemService(Context.VIBRATOR_SERVICE);

   long[] pattern = {0, 500, 200, 500};

   if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
       vibrator.vibrate(VibrationEffect.createWaveform(pattern, -1));
   } else {
       vibrator.vibrate(pattern, -1);
   }
   ```

   В массиве `pattern` указывается чередование пауз и вибраций. Значение `-1` означает, что повторять паттерн не нужно.

---

6. **Как получить доступ к камере для предварительного просмотра? Какие классы для этого используются?**

   Для доступа к камере необходимо добавить разрешение `CAMERA` в `AndroidManifest.xml` и запросить его во время выполнения приложения.

   В данной работе для предварительного просмотра использовалась библиотека CameraX.

   Основные классы:
- `PreviewView` — отображает изображение с камеры;
- `ProcessCameraProvider` — управляет подключением камеры;
- `Preview` — отвечает за предварительный просмотр;
- `CameraSelector` — выбирает камеру;
- `ImageCapture` — используется для создания снимка.

---

7. **Что произойдёт, если попытаться использовать опасное разрешение без его запроса во время выполнения на Android 6.0+?**

   Если попытаться использовать опасное разрешение без запроса во время выполнения, приложение не получит доступ к нужной функции. В некоторых случаях может возникнуть ошибка `SecurityException`.

   Например, если попытаться открыть камеру без разрешения `CAMERA`, приложение не сможет получить доступ к камере и операция завершится ошибкой.

---

8. **Как проверить, есть ли у приложения определённое разрешение в данный момент?**

   Для проверки разрешения используется метод `ContextCompat.checkSelfPermission()`.

   Пример:

   ```java
   if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
           == PackageManager.PERMISSION_GRANTED) {
       startCamera();
   } else {
       cameraPermissionLauncher.launch(Manifest.permission.CAMERA);
   }
   ```

   Если результат равен `PackageManager.PERMISSION_GRANTED`, значит разрешение уже выдано. Если нет — его нужно запросить у пользователя.

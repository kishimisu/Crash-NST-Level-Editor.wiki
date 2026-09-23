The free camera uses a different FOV parameter than the one exposed in the level editor.

To change the FOV of a free camera, follow these steps:

- Select the free camera (`StackCamera`) in the level editor.
- Click the camera’s file name to open its parent file.
- In the parent file, expand the `CStackCamera` object and locate the `CCoreCameraController` associated with the free camera.
- Select the `CCoreCameraController` and find the `_targetFov` property.
- Change `_targetFov` to your desired FOV value.

<img width="800" src="https://github.com/user-attachments/assets/7bdcd97f-25e2-4ffd-bf99-df64d216149c" />
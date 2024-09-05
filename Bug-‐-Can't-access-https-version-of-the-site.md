When I run the project I am not able to access the site from https://localhost:7204/home.html, only from http://localhost:5204/home.html. Which leads to also why some fetches fail.

<img width="1280" alt="2024-09-04_21h12_03" src="https://github.com/user-attachments/assets/e88783af-f7d0-480e-9fe7-bae8409fd804">

 I have identified that deleting lines 12 - 21 in file launchSettings.json, leaving only the https profile, will resolve the issue. Is this expected or is this a new bug discovered?

<img width="480" alt="2024-09-04_21h23_12" src="https://github.com/user-attachments/assets/27a29f16-698a-4ab2-b9aa-432d7ecb134d">
<img width="1280" alt="2024-09-04_21h26_49" src="https://github.com/user-attachments/assets/fcbb0cca-e137-4c99-819c-cfe5c87d5339">

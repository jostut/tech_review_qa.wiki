Running "/person" in Postman returns John Doe with an ID of 0. Looking at the database and how the database is built it should be a 1.

<img width="1280" alt="2024-09-09_00h42_07" src="https://github.com/user-attachments/assets/afccddbd-8041-4f7e-b62b-ec919411733d">
<img width="1280" alt="2024-09-09_00h45_58" src="https://github.com/user-attachments/assets/a39552f6-eb02-4996-8279-274a845e052d">


This got fixed by deleting the alias of Id, since PersonId is not in the contract of Person

<img width="1280" alt="2024-09-09_00h46_19" src="https://github.com/user-attachments/assets/9a598033-7d03-4826-9062-a2771b705973">
<img width="1280" alt="2024-09-09_00h46_49" src="https://github.com/user-attachments/assets/e558b43f-3efb-49bb-9b52-631fef7d14e0">

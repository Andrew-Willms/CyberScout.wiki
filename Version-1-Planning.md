Version 1 of the CCSS is intended to be used to scout the 2023 FRC game Charged Up.

### General Structure

The first version of the CCSS will contain the following components:

- GameMaker: A .Net Maui desktop appthat creates Game Specifications that will be used to generate the scouting interface. The GameMaker will be first built for Windows computers but, if time allows, deployment to other operating system could be enabled.

- ScoutingApp: A .Net Maui mobile app that displays the scouting interface based on the game specifications and generates QR codes containing the scouted data. If there is not sufficient time to implement ways of importing Game Specification files into the ScoutingApp the Game Specification for the 2023 game will be distributed in the ScoutingApp. The ScoutingApp will be first built for Android devices but, if time allows, deployment to other operating systems could be enabled.

- QrCodeScanner: A .Net Maui mobile app that scans the QR codes and consolidates the scouting data on a single device. The ScoutingApp will be first built for Android devices but, if time allows, deployment to other operating systems could be enabled.

- DataIngester: A .Net Maui desktop app that scans for connected devices with the QrCodeScanner and copies the data from the device into a csv file on the computer. The GameMaker will be first built for Windows computers but, if time allows, deployment to other operating system could be enabled.

- DataViewer: An Excel spreadsheet to enable the easy viewing and sorting of the scouted data. The spreadsheet will be linked to the csv file that the DataIngester copies the scouting data to.

### Results of Time Constraints

Due to time constraints the GameMaker was only made for Windows, the ScoutingApp was only made for Android, the ScoutingApp was distributed with the game specification for 2023, the QrCodeScanner was only made for Android, and the DataIngester was only made for windows.
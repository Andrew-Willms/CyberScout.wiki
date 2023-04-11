_Note: Version 1 of the CCSS is intended to be used to scout the 2023 FRC game Charged Up. We had to make this compromise due to time constraints, but future versions should be compatible with any game. In addition Version 1 of the CCSS is intended for internal use only, but we intend to publish future versions in a more robust manner and with more thorough instructions._

### Previous Years
During the 2022 season our scouts used a Windows laptops and a WinForms application to scout competitions. This had several drawbacks, namely:
- It required sourcing numerous Windows laptops since many students did not have access to one.
- The Windows laptops required frequent charging.
- Between matches data was transferred via USB stick to a central computer. This took to long and meant we were rushing to transfer files between every match.
- The application was only designed to work for the 2022 FRC game and making an application for future games would require a complete rewrite.

This year we set out to solve these problems by:
- Replacing Windows laptops with mobile devices (which students have better access too and require less frequent charging).
- Transferring data using QR codes.
- Beginning to build out the infrastructure of our scouting system so that it could collect data on any game.

### General Structure

The first version of the CCSS will contain the following components:

- GameMaker: A .Net Maui desktop appthat creates Game Specifications that will be used to generate the scouting interface. The GameMaker will be first built for Windows computers but, if time allows, deployment to other operating system could be enabled.

- ScoutingApp: A .Net Maui mobile app that displays the scouting interface based on the game specifications and generates QR codes containing the scouted data. If there is not sufficient time to implement ways of importing Game Specification files into the ScoutingApp the Game Specification for the 2023 game will be distributed in the ScoutingApp. The ScoutingApp will be first built for Android devices but, if time allows, deployment to other operating systems could be enabled.

- QrCodeScanner: A .Net Maui mobile app that scans the QR codes and consolidates the scouting data on a single device. The ScoutingApp will be first built for Android devices but, if time allows, deployment to other operating systems could be enabled.

- DataIngester: A .Net Maui desktop app that scans for connected devices with the QrCodeScanner and copies the data from the device into a csv file on the computer. The GameMaker will be first built for Windows computers but, if time allows, deployment to other operating system could be enabled.

- DataViewer: An Excel spreadsheet to enable the easy viewing and sorting of the scouted data. The spreadsheet will be linked to the csv file that the DataIngester copies the scouting data to.
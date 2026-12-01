# CORE XY 3Printer
[slack thread](https://hackclub.slack.com/archives/C0C9B7FHY3A/p1794753977402979) 
[fallen page](https://fallen.hackclub.com/projects/prj_vBgFoo)

This is my Core XY 3D printer made for Hackclub's Fallen 2026

# Project Status
<table>Incomplete
    <tr>
        <th>Item</th>
        <th>Status</th>
    </tr>
    <tr>
        <td>CAD Model</td>
        <td>Ongoing</td>
    </tr>
    <tr>
        <td>Physical Model</td>
        <td>Ongoing</td>
    </tr>
    <tr>
        <td>Electronics (Wiring)</td>
        <td>Waiting on Shipping</td>
    </tr>
    <tr>
        <td>Code</td>
        <td>Not Started</td>
    </tr>
    <tr>
        <td>BOM</td>
        <td>Not Started</td>
    </tr>
    <tr>
        <td>Github Repo (This)</td>
        <td>Ongoing</td>
    </tr>
</table>

# Printer Specs

This printer has a total dimension of about 340mm\*340mm\*340mm and a build volume of about 200mm\*200mm\*200mm. I will be using the RepRap Arduino Mega Pololu Shield 1.4 along with the Arduino Mega for the microcontroller. A custom PCB is planned for will not be in the project demo in shenzhen due to time constraints.

The printer uses 3 NEMA 17 Stepper motors along with the DRV8825 Stepper driver for its axis. I use my own Bambu labs X1C as reference to design the printer, and thus the printbed is controlled by three lead screws connected with a timing belt. The X and Y axis are different from conventional designs as I have opted to control them seperatly, one stepper for each axis.

The printer uses the B3D V6 Hotend fed via a bowden drive with another stepper.
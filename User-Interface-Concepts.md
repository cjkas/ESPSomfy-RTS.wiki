ESPSomfy RTS implements a free-standing web server on the ESP32.  Pages served by ESPSomfy RTS are built using a mobile first strategy.  The expectation is that for most functions you should be able to use your finger to send commands and adjust data and the screen formatting should adjust to fit the boundaries of your device.  

This web server provides two distinct operating modes Home and Configuration.  The Home mode isolates the configuration from normal operation of your RTS controlled motors.

# Home Mode
When first loading the ESPSomfy RTS user interface in your browser, the Home page is displayed.  From here all configured motors can be operated and the configuration pages are obscured.  Each of the items you have configured will appear in this listing with the groups appearing at the top of the list and the individual motorized devices appearing under the last group.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/721fab20-3765-40eb-b516-600fde06b009)

Each configured entity is separated by a dotted line with the name and position icons on the left and the button controls on the right.  

## Individual Motor Controls
The control display differs for each type of individual motor control.  For instance, the blind below with an integrated tilt mechanism is shown below.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/5db83a36-394c-4bcd-97e1-5858211f45af)

### 1 - Position indicator
The position indicator shows the current lift position of a blind while the numeric percentage shows the current tilt position of the slats.  To set the position of these items to a particular slider tap or click the position indicator icon and a positioner interface will appear with sliders to set each positional option on the motor.

### 2 - Assigned Name
The name you provide (Up to 20 characters) for the motor will appear here.

### 3 - Current My Position
The my position is the saved position of the motor.  When the motor is at rest pressing the my position will move this blind to 37% of closed and set the slats to 20% of closed.

### 4 - Control Buttons
The control buttons mirror the most common 3 buttons on RTS remotes.  Awnings also provide a sun sensor control for enabling and disabling the sun function.

## Positioner Interface
The positioner interface provides the ability to set a target position for each positional option for the motor.  This interface is only available for individual motors as its definition is ambiguous for members of a group.  After clicking on the position icon the positioner interface will be displayed obscuring the controls for the motor which the position is being set.  If the motor(s) are currently in motion the sliders will be preset to the current target position.

To dismiss the interface either click/tap outside of its boundary or select a position with any slider.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/9be7ae74-3113-41c1-b5a9-161cd1ec4276)

### 1 - Assigned Name
The name of the current motor for which the position is to be set.

### 2 - Target Lift Position
The current/new target lift position for the motor.  Grab the circular thumb and slide left or right to set a new target position.

### 3 - Target Tilt Position
The current/new target tilt position for the motor if the configured device has tilt capabilities.  If there is no tilt abilities for the device then this slider will not be included.

## Favorite My Position Setter
This setter provides the ability to configure the my position for the motor.  RTS motors have exactly one favorite position that is stored on the motor.  This position is activated by short pressing the my/stop button while the motor is at rest.

To set/unset the current my position press and hold the my button.  While pressing this button it will nervously flicker.  When the my position setter appears simply release the button.  From this interface you can set a new my position or clear the existing one.  When the interface first opens it will display the current position of the motor.

Only one favorite can be set at any given time and when the my position sliders are at the current my position the my favorite will be cleared.  If the sliders are not set to the current position a new favorite will be stored in the motor.  The text of the button will change to indicate which option is being performed.  For instance, below this blind has the favorite set to 37% lift and 20% tilt.  When both sliders are in the current position the my position is cleared and if either slider is in another position this new position will be set.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/bc434cf8-0456-4619-b3b8-44744e566bbd)
![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/1b644926-366b-45a5-96af-99072b9837e8)

The user interface for setting a my position is designed to give you all the information required to successfully and reliably set a my position.  Like the positioner interface this will appear obscuring the current controls for the target motor.  However it can only be dismissed by pressing the command button or the cancel button.  Clicking elsewhere or setting a slider will not dismiss the interface.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/03cdd1a3-7e76-40b0-922e-7027aa4da289)

### 1 - Assigned Name
The name that was assigned to the motor.

### 2 - Target Lift Favorite Position
The target lift position for the my favorite.

### 3 - Target Tilt Favorite Position
If the motor is equipped with a tilt position you can set the target with this slider.  If the motor is not equipped with a tilt position this slider will not appear.

### 4 - Command Button
This button will either set or clear the my favorite position.  If the slider(s) match the current lift and target position this button will appear red in color and the text will change to Clear My Position.

### 5 - Current Favorite
This display shows the current favorite set on the motor for lift and tilt (if so equipped).  Clicking on the numeric percentages will move the sliders to the selected position.

***TIP:*** If you previously had a my favorite set and ESPSomfy RTS was not installed when this favorite was set, you must choose a new favorite position that is different from the one stored on the motor.  After that ESPSomfy RTS will be aware of the motor settings and be able to clear/set my favorites using the setter.

# Configuration Mode
Configuration mode provides all the installer options for the ESPSomfy RTS device.  There are many options available for configuring ESPSomfy RTS and as a result the user interface must have navigation controls.

## Screen Layout
The screen layout is defined below.

### 1 - Network Status
The current status of the network.  The information displayed here will change depending on whether the device is connected using WiFi or hardwired ethernet.

### 2 - Mode Selector
Use this icon to switch between home mode or configuration mode.  When in configuration mode the icon will change to a Home icon and when in Home mode it will switch to a gears icon.

### 3 - Configuration Section
The configuration is broken into 4 distinct sections.  Each section allows you to define specific options related to its title.

### 4 - Section Tabs
The tabs displayed in this section reflect the available options for the selected section.  It is designed to provide logical selections and targeted configuration options.  This maintains an understandable level of complexity for the software.

## System Section
The system section allows for base configuration of the software.  In this sections items such as the primary server options, security, and firmware updates.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/2df1272e-d714-46f2-9415-65fb7d3d4780)

### Options Tab
In the options tab you can set the following information for your ESPSomfy RTS device

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/8fc2ea72-b40a-4adf-b335-89a12079598a)

#### Host Name
This is the name that is broadcast for your device
#### Time Zone
From this dropdown you can select the timezone.  Please note that not all available timezones have been included in the list.  This is because this list is potentially very massive so where there are duplicate timezones only the first option in the timezone database is provided.  If yours is not listed look for a city that shares your time zone.
#### NTP Time Server
The ESP32 does not have an integrated real time clock.  As a result, it uses a timeserver to acquire the current coordinated time for your timezone.  This can be configured to use a time server that is local to your network.
#### Broadcast uPnP over SSDP
By checking this box ESPSomfy RTS will publish the universal plug and play interface on your network.  This allows for discovery of the device on some networks.  For instance, if you are running a windows environment each ESPSomfy RTS device will appear in the network section when the device is booted.  Keep in mind ESPSomfy RTS will always publish itself and its services over MDNS.

### Security Tab
The security tab allows you to configure your authentication options and permissions.  While the permission list is limited, this should provide you with the ability to allow control of the ESPSomfy RTS device on your network.

#### Secure Config Only
When this box is checked users on the network will not need to login to the ESPSomfy RTS device to operate the configured motors.  However, they will be required to login when the mode changes from Home Mode to Configuration Mode.

#### Security Type
The security type allows you to set authentication in three specific modes.  After selecting a mode the screen will change with the options available for that mode.  The available modes are None, Pin Entry, and Password

##### None
No separate login required

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/b5712f36-3476-4c29-a7ea-2e43f6f309c4)

##### Pin Entry
A pin login is provided when the permissive mode is selected

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/e9bc8d79-76e3-497f-a559-b5797bcb3e87)

##### Password
A username and password login is provided when the permissive mode is selected.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/49b06c4b-a9dc-48d4-85c7-61a30219d95c)

### Firmware Tab
The firmware tab provides all the interfaces for backing up and restoring your device as well as installing firmware updates.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/ec26b621-93ab-4b13-9b07-f7b9a4080359)

## Network Section
The network section allows for configuration of the network interfaces to include the adapter, IP/DHCP settings, and MQTT interfaces

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/945bfc2d-6377-477b-bebd-db40867f4fb7)

### Adapter Tab
The adapter tab indicates how the ESPSomfy RTS device will connect to your network.  From here you can indicate whether you will be using WiFi or hardwired ethernet and provide the options for either one of them.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/be9bc592-3de2-47e6-8175-7b48480587c6)

#### Use Ethernet
When the Use Ethernet box is checked the configuration options for your ethernet adapter will be displayed.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/0a8afa6d-6b99-4c3b-880a-9a5f085520a1)

### DHCP/Static IP Tab
From this tab you can set your ESPSomfy RTS device to use Domain Host Control Protocol (DHCP) from your router (recommended) or configure a static IP address.  Honestly you should use the features of your router to reserve an address for the device.  But if you are set in your old-school ways, I have provide you with this ability.

#### Acquire IP Address automatically (DHCP)
When this options is unchecked the ip address configuration will be displayed.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/06c21d49-b623-4200-a018-6f5e41f12751)

### MQTT Tab
In this tab you can identify the MQTT broker for your configuration.  ESPSomfy RTS will communicate its state to this broker and allow MQTT commands to operate the configured shades and groups.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/abd5a8ec-2486-45fc-bb1f-07f0f28dc5db)

## Somfy Section
In this section you can configure the individual shade motors and groups.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/ec51d7a1-395e-44b4-bed8-f9d95703d223)

## Radio Section
In this section you can configure the settings your CC1101 transceiver and review the communication logs.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/0a5c1224-1f9c-4c4a-a04d-9b9f89767368)

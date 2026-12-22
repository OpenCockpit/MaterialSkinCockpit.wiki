# Menu Map

Where to find things.

## From the picture

While you watch TV, the keys of the remote lead to everything.

```mermaid
flowchart LR
    TV["Live TV"]
    TV -- "OK" --> IB["Infobar<br/>channel, programme now and next"]
    TV -- "UP / DOWN, CH+ / CH-" --> Z["next / previous channel"]
    TV -- "LEFT / RIGHT" --> CL["Channel list"]
    TV -- "EPG" --> EPG["TV guide"]
    TV -- "MENU" --> M["Main menu"]
    CL -- "UP / DOWN" --> B["Bouquets"]
    CL -- "previous / next" --> G["Genres"]
    CL -- "red" --> A["All channels"]
    CL -- "green" --> S["Satellites"]
    CL -- "yellow" --> P["Providers"]
    CL -- "blue" --> F["Favourites: the cards again"]
```

## The menus

**MENU** opens the main menu, a row of cards. **Setup** opens a grid of icons with everything you can set. Press **EXIT** to go back one
step, and **MENU** to leave the menus. In the main menu the four **color buttons** are shortcuts to a menu or plugin of your choice
(by default red: Standby & Restart, green: JobCockpit, yellow: ViX menu), and **MENU** there opens the screen where you assign them, see
[Setting Up](Use-Case-Setting-Up#color-buttons-of-the-main-menu).

```mermaid
flowchart LR
    MENU(["MENU"]) --> SETUP["Setup"]
    MENU --> PLUG["Plugins"]
    MENU --> TIM["Timers"]
    MENU --> INFO["Information"]
    MENU --> POW["Standby & Restart"]

    SETUP --> DVB["DVB Channels"]
    SETUP --> AV["Audio & Video"]
    SETUP --> TUN["Tuners & Scanning"]
    SETUP --> EPGM["EPG"]
    SETUP --> UI["User Interface"]
    SETUP --> NET["Network"]
    SETUP --> CI["Common Interface"]
    SETUP --> SOFT["Softcam Management"]
    SETUP --> STO["Storage"]
    SETUP --> REC["Recordings, Playback & Timeshift"]
    SETUP --> TIME["Time"]
    SETUP --> CEC["HDMI-CEC"]
    SETUP --> SYS["System"]
    SETUP --> VIX["ViX"]

    DVB --> D1["All Channels"]
    DVB --> D2["Satellites"]
    DVB --> D3["Providers"]
    DVB --> D4["LastScanned"]

    TUN --> T1["Tuner Setup"]
    TUN --> T2["Automatic Scan"]
    TUN --> T3["Manual Scan"]

    UI --> U1["Skin Selection"]
    UI --> U2["Channel Selection"]
    UI --> U3["Language"]
    UI --> U4["Parental Control"]

    SYS --> Y1["Material skin setup"]
    SYS --> Y2["Software update"]
    SYS --> Y3["Logs"]
    SYS --> Y4["Factory Reset"]

    TIM --> TI1["Timers"]
    TIM --> TI2["Power Timers"]

    INFO --> I1["About"]
    INFO --> I2["Network"]
    INFO --> I3["Service"]
```

## I want to...

| I want to... | Go to |
|---|---|
| populate bouquets with DVB channels, and select by channels, satellites or providers | MENU > Setup > DVB Channels |
| see what the last channel scan found | MENU > Setup > DVB Channels > LastScanned |
| search for channels | MENU > Setup > Tuners & Scanning > Automatic Scan |
| change the audio or the picture | MENU > Setup > Audio & Video |
| set up the TV guide | MENU > Setup > EPG |
| change the skin | MENU > Setup > User Interface > Skin Selection |
| choose the cards or the classic channel list | MENU > Setup > System > Material skin setup |
| set the network | MENU > Setup > Network |
| look after recordings, playback and timeshift settings | MENU > Setup > Recordings, Playback & Timeshift |
| plan or check timers | MENU > Timers |
| install or remove plugins | MENU > Plugins |
| see the state of the receiver | MENU > Information |
| update the software | MENU > Setup > System > Software update |
| restart, switch off or go to standby | MENU > Standby & Restart |

The entries of the menus depend on the plugins and the hardware of your receiver: an entry is only there if the plugin is installed and the
receiver has what it needs.

For the choosing of channels see [Choosing a Channel](Use-Case-Choosing-a-Channel), for the settings of the skin
[Setting Up](Use-Case-Setting-Up).

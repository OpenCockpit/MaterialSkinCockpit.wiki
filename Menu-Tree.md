# Menu tree

All screens of the skin, sorted by the way you get to them: the **MENU** tree first, then the screens of
watching TV, the plugins, the wizards and the dialogs. Use it to find the screen that draws an entry, or to see
which screen a new menu entry or plugin will use.

How to read it:

* A name in `code` is the name of a skin screen (`screen_<Name>.yml` in the sources). An entry without a
  name is drawn by the screen of the entry above it (a menu entry that is not a screen, such as a Restart, has none).
* **`Setup`** is the generic settings screen, a list of settings with the colour-key footer. Every entry that
  opens a *setup* (Settings, Customize, Playback, ...) uses it, and so do the screens built on it: Time,
  Recording, Timeshift, Factory Reset, Password, MultiBoot Image Selector, Material skin setup, ...
* A menu is drawn by `MenuHorizontal` (*Menu style* *Horizontal*, the default of this skin: a grid of tiles)
  or by `Menu` (*Menu style* *Standard*: a list). In the list style the main menu, Setup, System, Scan and
  Information have a variant of their own: `menu_mainmenu`, `menu_setup`, `menu_system`, `menu_scan`,
  `menu_information`. A menu can be sorted by the user (`MenuSort`).
* *(plugin)* marks an entry that a plugin adds to a menu. It is only there if the plugin is installed and the
  box has the hardware for it.

## 1. MENU

**Main menu**

* **Image Manager** `VIXImageManager` *(plugin: ViX)*
* **Setup**
  * **DVB Channels** *(menu of this skin)*: All Channels, Satellites, Providers, LastScanned; each opens the
    channel list `ChannelSelectionCards` (the long list, in a window of its own)
  * **Audio & Video**
    * Settings `Setup` (the video mode `VideoMode`)
    * Automatic Language `Setup`
    * Video enhancement `VideoEnhancementSetup` *(plugin)*
  * **Tuners & Scanning**
    * Tuner Setup `NimSelection`, then the tuner `NimSetup`; a satellite tuner opens `SatNimSelection`,
      `SelectSatsEntryScreen`, `AutoDiseqc`, `TunerScreen`, `Dish`, `Dishpip`, `RotorNimSelection`
    * Miscellaneous `Setup`
    * Automatic Scan `ScanSimple`, Manual Scan `ScanSetup`; while it runs `ServiceScan`, `ScanStatus`
    * Fallback Configuration `Setup`
    * Satellite equipment setup `Setup` *(plugin)*
    * Signal finder `Satfinder` *(plugin)*
    * Positioner setup `PositionerSetup`, `PositionerSetupLog` *(plugin)*
    * Cable Scan `CableScanScreen`, `CableScanStatus` *(plugin)*
    * FastScan `FastScanScreen`, `FastScanStatus` *(plugin)*
  * **EPG**
    * Settings, Single EPG, Grid EPG, Infobar Single EPG, Infobar Grid EPG, Multi EPG `Setup`
    * Load, Save & Delete EPG Cache: three entries that ask `MessageBox`
    * EPGRefresh `EPGRefreshConfiguration`, `EPGRefreshServiceEditor`, `EPGRefreshProfile` *(plugin)*
    * OpenTV EPG downloader *(plugin)*
  * **User Interface**
    * Settings, Channel Selection `Setup`
    * Skin Selection: GUI Skin `SkinSelector`; Skin Configuration *(plugin)*
    * On Screen Display: 3D Setup `OSD3DSetupScreen`, OSD Position `Setup`
    * Front Panel Display: Settings `Setup`, Skin `SkinSelector`
    * Button Setup `ButtonSetup`, `ButtonSetupSelect`
    * Subtitles `Setup`
    * Language `LanguageSelection`
    * Parental Control `ParentalControlSetup`, then `ParentalControlEditor`, `PinInput`, `PinInputPopup`
  * **Network**
    * Device `NetworkAdapterSelection`, then the adapter `AdapterSetup`, `AdapterSetupConfiguration`,
      `NameserverSetup`, `NetworkAdapterTest`, `WlanScan`, `WlanStatus`
    * Mounts `NetworkMountsMenu`, then `NetworkBrowser`, `AutoMountManager`, `AutoMountView`, `AutoMountEdit`
    * Utilities: FTP, NFS, OpenVPN, Samba, Telnet `NetworkServiceSetup`; Inadyn `NetworkInadyn`
      (log `NetworkInadynLog`); MiniDLNA `NetworkMiniDLNA`; uShare `NetworkuShare`, `uShareSelection`;
      the log of OpenVPN `NetworkVpnLog`
    * Password `Setup`
  * **Common Interface**
    * Common Interface `CiSelection`, then `CIconfigMenu`, `MMIDialog`
    * Common interface assignment `CIselectMainMenu`, `CIconfigMenu`, `CAidSelect` *(plugin)*
  * **Softcam Management**
    * OScam/Ncam Info `OscamInfoMenu`, `OscamInfoConfigScreen`
    * Settings, Softcam Script, SoftCSA / DmxCSA Settings, Stream Relay Settings `Setup`
    * Softcam Manager `VIXSoftcamManager`, `VIXStartCam`, `VIXStopCam` *(plugin: ViX)*
  * **Storage**
    * Settings `Setup`
    * Initialize Devices, Filesystem Check `HarddiskSelection`, then the device `HarddiskSetup`
  * **Recordings, Playback & Timeshift**: Recording, Playback, Timeshift `Setup`; Stream proxy, Timeshift
    Cockpit *(plugins)*
  * Time `Setup`
  * **System**
    * Customize `Setup`
    * Logs: Settings `Setup`; Log Manager `LogManager`, `LogManagerFb`, `LogManagerViewLog`
    * Software update: Settings `Setup`; Software update `UpdatePlugin`; Package Manager `PackageManager`
      *(plugin: ViX)*
    * Input Devices `InputDeviceSelection`, `InputDeviceSetup`
    * Keyboard `Setup`
    * Factory Reset `Setup`
    * Material skin setup `Setup` *(this plugin)*
  * HDMI-CEC `Setup`
  * **ViX** *(plugin: ViX)*: Backup manager `VIXBackupManager` (`VIXBackupManagerMenu`,
    `VIXBackupManagerLogView`, `BackupScreen`, `BackupSelection`, `RestoreMenu`, `RestoreScreen`); Image manager
    `VIXImageManager` (`ImageManagerDownload`); Install local extension `VIXIPKInstaller`, `IpkgInstaller`;
    Mount manager `VIXDevicesPanel`; Script runner `VIXScriptRunner`; Swap manager `VIXSwap`
* **Plugins** `PluginBrowser`; the download of plugins `PluginDownloadBrowser`
* **Timers**
  * Timers `TimerEditList`, then a timer `TimerEntry`, its log `TimerLog`, a clash `TimerSanityConflict`
  * Cron Timers `CronTimers`
  * Power Timers `PowerTimerEditList`
* **Information**
  * About, Devices, Memory, System Swaps, BoxInfo `AboutOE` (the screens built on enigma2's AboutBase all
    ask for `AboutOE`, which is drawn like `About`)
  * Network `SystemNetworkInfo`
  * Service `ServiceInfo`
  * Streaming Clients `StreamingClientsInfo`
* Media player `MediaPlayer` *(plugin)*
* DVD player `DVDPlayer` *(plugin)*
* VCR Scart: switches, no screen
* **Standby & Restart**: Standby `Standby`; Restart GUI, Reboot, Deep Standby, Recovery Mode ask
  `MessageBoxSimple` and show `QuitMainloopScreen`; MultiBoot Image Selector `Setup`

## 2. Watching TV

Not in a menu: the keys of the remote open them.

**Infobar and overlays**

* The infobar `InfoBar`; second infobar `SecondInfoBar`, `SecondInfoBarSimple`; radio `RadioInfoBar`;
  the EPG of the infobar `GraphicalInfoBarEPG`
* Volume `Volume`, mute `Mute`, buffering `BufferIndicator`, RDS `RdsInfoDisplay`
* State of recording and playback `PVRState`, `TimeshiftState`, `TimeshiftLive`
* A key without a function `UnhandledKey`; the number of a channel `NumberZap`, `NumberZapExt`; subservices
  `SubservicesQuickzap`; the last channels `HistoryZapSelector`; the chapter of a DVD `ChapterZap`
* Audio and subtitles: `AudioSelection`, `AC3LipSync`, `AC3LipSyncSetup`, `SubtitleDisplay`,
  `QuickSubtitlesConfigMenu`, `QuickSubtitlesClearRests`
* Picture in picture `PiPSetup`, `PictureInPictureZapping`
* Extensions (blue key) `ExtensionsList`; ECM info `EcmInfoConfigMenu`
* Service information `ServiceInfo`, `ServiceInfoSimple`; the TV of another box `CurrentRemoteTV`

**Channel selection**

* `ChannelSelection`; the cards `ChannelSelectionCards` (also the long lists of all channels, satellites and providers); radio `ChannelSelectionRadio`; the plain list
  `SimpleChannelSelection`; the bouquets `BouquetSelector`, `SelectBouquet`
* The menu of a channel `ChannelContextMenu`; the lists of providers and satellites `myChannelSelection`,
  `myProviderSelection`

**EPG**

* Single EPG `EPGSelection`, multi `EPGSelectionMulti`, grid `GraphMultiEPG` (`GraphMultiEPGList`,
  `GraphMultiEpgSetup`), the older grid `GraphicalEPG`, `GraphicalEPGPIG`
* A programme `EventView`, `EventViewSimple`, `EventViewContextMenu`
* Search `EPGSearch`, `EPGSearchHistory`, `EPGSearchSetup`

**Recordings and timers**

* The list of recordings `MovieSelection`, `MovieSelectionSlim`; its menu `MovieContextMenu`; tags
  `MovieListTags`, `MovieTagEditor`, `TagEditor`; the sort `SortbyChoiceBox`; its settings
  `MovieBrowserConfiguration`; the recording paths `RecordPathsSettings`
* Play `MoviePlayer`; the question at the end of a recording `MovieoffChoiceBox`; the cut list `CutListEditor`,
  `CutListContextMenu`
* The question of a timer `RecordTimerQuestion`, `TimerSelection`; templated timers `TemplatedTimerEditList`
* Time and date input `TimeDateInput`, `MinuteInput`

## 3. Plugins

The plugin list (`PluginBrowser`) and the extensions menu (`ExtensionsList`) open these.

* **AutoTimer**: `AutoTimerOverview`, `AutoTimerEditor`, `AutoTimerFilterEditor`, `AutoTimerServiceEditor`,
  `AutoTimerSettings`, `AutoTimerImporter`, `AutoTimerPreview`, `AutoTimerHelp`, `AutoTimer`
* **EPG sources**: EPG Import `EPGImportConfig`, `EPGImportSources`, `EPGImportLog`, `EPGImportProfile`;
  CrossEPG `CrossEPG_Menu`, `CrossEPG_Setup`, `CrossEPG_Providers`, `CrossEPG_Ordering`, `CrossEPG_Extra`,
  `CrossEPG_Info`, `CrossEPG_About`; EPG save and load `EPGSaveLoadConfiguration`
* **Movie information**: TMDB `tmdb`, `tmdbScreen`, `tmdbScreenMovie`, `tmdbScreenPeople`, `tmdbScreenPerson`,
  `tmdbScreenSeason`; IMDb `IMDB`, `IMDbSetup`
* **Bouquets and scanning**: AutoBouquetsMaker `AutoBouquetsMaker`, `AutoBouquetsMaker_Menu`,
  `AutoBouquetsMaker_Setup`, `AutoBouquetsMaker_Ordering`, `AutoBouquetsMaker_KeepBouquets`,
  `AutoBouquetsMaker_HideSections`, `AutoBouquetsMaker_Log`, `AutoBouquetsMaker_About`; `Blindscan`,
  `BlindscanState`, `TerrestrialScan`, `MisPlsLcnScan`, `ScanIP`
* **Media**: `MediaPlayer`, `DVDPlayer`, pictures `picshow`, `Pic_Full_View`, `Pic_Exif`, `Pic_Setup`, files
  `FileBrowser`, `FilebrowserScreen`, `FilebrowserConfigScreen`, `DreamExplorerII`, VLC `VlcServerListScreen`,
  `VlcServerConfigScreen`, `VlcMediaListScreen`, `RemotePlayer`, `CatchupPlayer`
* **Internet TV and radio**: PlutoTV `PlutoTV`; YouTube `YouTubeMain`, `YouTubeSearch`; SHOUTcast
  `SHOUTcastWidget`, `SHOUTcastSetup`, `SHOUTcastStreamripperRecordingPath`; IPTV `M3UIPTVManagerConfig`,
  `M3UIPTVVoDMovies`
* **Other boxes**: Partnerbox `PartnerboxSetup`, `PartnerboxEntriesListConfigScreen`,
  `PartnerboxEntryConfigScreen`, `PartnerboxAutoTimerOverview`; remote timers `RemoteTimerScreen`,
  `RemoteTimer`, `RemoteTimerEntry`, `RemoteTimerSetup`, `RemoteTimerEPGList`, `RemoteTimerChannelList`,
  `RemoteTimerBouquetList`, `RemoteTimerEventView`
* **Weather**: `MSNWeatherPlugin`, `MSNWeatherPluginSearch`, `MSNWeatherPluginEntriesListConfigScreen`,
  `MSNWeatherPluginEntryConfigScreen`
* **Subtitles**: `SubsSetupGeneral`, `SubsSetupEmbedded`, `SubsSetupExternal`, `SubsSetupDVBPlayer`,
  `SubsSupportSettings`, `SubsSearch`, `SubsSearchSettings`
* **System tools**: Animations `AnimationSetupScreen`, `AnimationSetupConfig`; LCD display `LCDdisplayMenu`,
  `LCDdisplayConfig`, `LCDdisplayFile`; Bluetooth `BluetoothSetupScreen`, `BluetoothSetupConfig`,
  `BluetoothDevicesManager`, `BluetoothDiscoveryScreen`; Hotkey `HotkeySetup`, `HotkeySetupSelect`; `OpenWebifConfig`;
  `TranscodingSetup`; `ServiceAppDetectPlayers`; Picons `setPicon`, `setPiconCfg`; `downloader`; `UserManager`;
  `TempFanControl`; `VuplusKexec`; `HdmiTest`, `HdmiTestOptions`, `HdmiTestInfoScreen`; `SoftcamSetup`,
  `SoftwareManagerSetup`, `SoftwareUpdateChoices`; `DeviceMountSetup`, `DeviceMountPanelConf`,
  `DevicesMountPanel`, `HddSetup`; `RemoteControlCode`

## 4. Wizards and information screens

* The first start `StartWizard`, `DefaultWizard`, `LanguageWizard`, `VideoWizard`, `NetworkWizard`,
  `InstallWizardIpkgUpdater`
* Information: `MemoryInfo`, `CommitInfo`, `Troubleshoot`, `TranslationInfo`, `HelpMenu`, `ClockScreen`,
  `SelectImage`, `ImageManagerDownload`

## 5. Dialogs and helpers

* Questions and messages: `MessageBox`, `MessageBoxSimple`, `ChoiceBox`, `InputBox`, `TextBox`,
  `TextBoxSplit`, `TextBoxPigLess`, `UserDialog`, `LocationBox`
* Input: `VirtualKeyBoard`, `NumericalTextInputHelpDialog`
* Long jobs: `Console`, `JobView`, `Processing`

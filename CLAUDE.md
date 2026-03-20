# CLAUDE.md — WeatherXam (MeteoXamarinForms)

This file provides guidance for AI assistants working on the WeatherXam codebase.

---

## Project Overview

**WeatherXam** (solution name: MeteoXamarinForms) is a Xamarin.Forms cross-platform weather app targeting Android. It fetches weather data from the OpenWeatherMap API, stores it locally in SQLite, and presents it via a rich XAML-based UI with MVVM architecture.

- **Language**: C# (.NET Standard 2.0 for shared library)
- **UI Framework**: Xamarin.Forms 5.0.0.2012
- **Target Platform**: Android (API level 11.0)
- **Architecture**: MVVM via FreshMvvm
- **Build System**: MSBuild (Visual Studio 2022 / Azure Pipelines)

---

## Solution Structure

```
WeatherXam/
├── CLAUDE.md                           # This file
├── README.md                           # Project overview and screenshots
├── azure-pipelines.yml                 # CI/CD pipeline (Azure DevOps)
├── .gitignore / .gitattributes
├── MeteoXamarinForms.sln               # Visual Studio solution
├── Images/                             # Screenshots and demo GIF for README
└── MeteoXamarinForms/
    ├── MeteoXamarinForms/              # Shared cross-platform library (netstandard2.0)
    └── MeteoXamarinForms.Android/      # Android platform project
```

---

## Shared Library: `MeteoXamarinForms/MeteoXamarinForms/`

The shared project contains all cross-platform business logic, UI definitions, and models.

```
MeteoXamarinForms/
├── App.xaml / App.xaml.cs             # Application root and bootstrap
├── Assets/                            # Embedded fonts (material design icons)
├── Converters/
│   └── IntToDoubleConverter.cs        # XAML value converter
├── CustomControls/                    # Bindable custom control definitions
│   ├── CustomEntry.cs
│   ├── CustomPicker.cs
│   └── CustomSearchBar.cs
├── Data/
│   └── WeatherData.cs                 # Static/seed data helpers
├── Extensions/
│   ├── ToolExtension.cs               # Weather icon resolution, unit conversion utilities
│   └── StringExtensions.cs
├── Helpers/
│   ├── IEnvironment.cs                # Platform environment interface
│   ├── PopupExtension.cs              # Helpers for Rg.Plugins.Popup
│   ├── Settings.cs                    # Typed wrappers for Xamarin.Essentials Preferences
│   ├── Theme.cs                       # Applies light/dark theme at runtime
│   └── ThemeConfiguration.cs         # Color palette definitions
├── Models/                            # Data models (also used as SQLite ORM entities)
│   ├── Root.cs                        # Top-level weather data (lat/lon, Current, Hourly, Daily)
│   ├── Current.cs, Hourly.cs, Daily.cs, Temp.cs, FeelsLike.cs, Rain.cs, Weather.cs
│   ├── CityManager.cs                 # Saved city record
│   ├── DayPrevision.cs                # Daily forecast display model
│   ├── HourPrevision.cs               # Hourly forecast display model
│   ├── Language.cs                    # Language enum/constants
│   ├── RefreshFrequency.cs            # Auto-refresh interval options
│   ├── Ticker.cs                      # Ticker/scroll text model
│   └── Unit.cs                        # Temperature unit enum (metric/imperial/standard)
├── PageModels/                        # ViewModels (MVVM)
│   ├── Base/
│   │   └── PageModelBase.cs           # Base ViewModel: INotifyPropertyChanged + SetProperty<T>
│   ├── WeatherPageModel.cs            # Main weather display logic
│   ├── SearchPageModel.cs             # Location search and geolocation
│   ├── CityPageModel.cs               # Manage saved cities
│   ├── SettingPageModel.cs            # App settings (units, language, refresh)
│   ├── AboutPageModel.cs              # About page
│   └── DayPopupPageModel.cs           # Day detail popup
├── Pages/                             # XAML views
│   ├── WeatherPage.xaml / .xaml.cs
│   ├── SearchPage.xaml / .xaml.cs
│   ├── CityPage.xaml / .xaml.cs
│   ├── SettingPage.xaml / .xaml.cs
│   ├── AboutPage.xaml / .xaml.cs
│   └── DayPopupPage.xaml / .xaml.cs
├── Profiles/
│   └── CityManagerProfile.cs          # AutoMapper: Root → CityManager
├── Resx/
│   ├── AppResources.resx              # Localization strings (en/es/fr)
│   └── AppResources.Designer.cs       # Auto-generated resource accessors
└── Services/
    ├── ISQLite.cs                     # Platform SQLite connection factory interface
    ├── SQLiteDataContext.cs           # Singleton async DB context (CRUD operations)
    ├── Toast/
    │   └── IToastService.cs           # Toast notification interface
    └── Weather/
        ├── IWeatherService.cs         # Weather API interface
        └── WeatherService.cs          # OpenWeatherMap One Call API implementation
```

---

## Android Platform Project: `MeteoXamarinForms/MeteoXamarinForms.Android/`

Contains Android-specific implementations of shared interfaces, custom renderers, and native resources.

```
MeteoXamarinForms.Android/
├── MainActivity.cs                    # FormsAppCompatActivity entry point
├── SplashActivity.cs                  # Splash screen activity
├── Assets/                            # Lottie animation JSON files, icon font
├── DependencyServices/                # Implements shared interfaces for Android
│   ├── SQLiteAndroid.cs               # ISQLite → creates Weathers.db3 in AppDataDirectory
│   ├── ToastService.cs                # IToastService → Android Toast
│   └── EnvironmentService.cs          # IEnvironment → platform info
├── Renderers/                         # Custom control renderers
│   ├── CustomEntryRenderer.cs
│   ├── CustomPickerRenderer.cs
│   └── CustomSearchBarRenderer.cs
├── Resources/
│   ├── drawable/                      # Weather icons, background drawables
│   ├── mipmap-*/                      # App icons (multiple densities)
│   ├── layout/Activity_Splash.xml     # Splash layout
│   └── values/ (colors.xml, styles.xml)
└── Properties/
    ├── AndroidManifest.xml            # App permissions and configuration
    └── AssemblyInfo.cs
```

---

## Architecture: MVVM with FreshMvvm

The project strictly follows **MVVM**. Never put business logic in page code-behind files.

### Layers

| Layer | Location | Base Class / Pattern |
|-------|----------|----------------------|
| View | `Pages/*.xaml` | `ContentPage` (XAML) |
| ViewModel | `PageModels/*.cs` | `PageModelBase` → `FreshBasePageModel` |
| Model | `Models/*.cs` | Plain C# with SQLite ORM attributes |
| Service | `Services/*.cs` | Interface + implementation |

### PageModelBase Pattern

All ViewModels extend `PageModelBase`:

```csharp
public class PageModelBase : FreshBasePageModel, INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));

    protected bool SetProperty<T>(ref T storage, T value, [CallerMemberName] string propertyName = null)
    {
        if (EqualityComparer<T>.Default.Equals(storage, value)) return false;
        storage = value;
        OnPropertyChanged(propertyName);
        return true;
    }
}
```

Always use `SetProperty<T>()` for bindable properties to trigger UI updates.

### FreshMvvm Navigation

Navigation uses FreshMvvm's IOC container. Pages and PageModels are linked by naming convention (`WeatherPage` ↔ `WeatherPageModel`). Use `CoreMethods.PushPageModel<TPageModel>()` for navigation.

---

## Key Services

### WeatherService

**File**: `Services/Weather/WeatherService.cs`

Calls the OpenWeatherMap One Call API:

```
GET https://api.openweathermap.org/data/2.5/onecall
  ?lat={lat}&lon={lon}
  &exclude=minutely,alerts
  &appid={apiKey}
  &lang={lang}         // "en", "es", or "fr"
  &units={units}       // "metric", "imperial", or "standard"
```

- API key is hardcoded in `WeatherService.cs`
- Deserializes response into `Root` using `Newtonsoft.Json`
- Returns `Task<Root>`

### SQLiteDataContext

**File**: `Services/SQLiteDataContext.cs`

- Singleton pattern — access via static instance
- Database file: `Weathers.db3` in `FileSystem.AppDataDirectory` (Android-specific path provided by `SQLiteAndroid`)
- All operations are **async**
- Uses `SQLiteNetExtensions` for ORM relationships (`[OneToOne]`, `[OneToMany]`, `[ForeignKey]`)
- Key methods: `AddRoot`, `GetRootAsync`, `UpdateRootAsync`, `DeleteAsync`, `GetCityManager`

### SQLite ORM Conventions

Models use `sqlite-net-pcl` attributes:

```csharp
[PrimaryKey, AutoIncrement]
public int Id { get; set; }

[OneToMany(CascadeOperations = CascadeOperation.All)]
public List<Hourly> Hourly { get; set; }

[ForeignKey(typeof(Root))]
public int RootId { get; set; }
```

Tables: `Root`, `Weather`, `Current`, `Hourly`, `Daily`, `Temp`, `FeelsLike`, `Rain`, `CityManager`

---

## App Settings / Preferences

Stored via `Xamarin.Essentials.Preferences`:

| Key | Values | Default | Used in |
|-----|--------|---------|---------|
| `"UnitParameter"` | `"metric"` / `"imperial"` / `"standard"` | `"metric"` | WeatherService, WeatherPageModel |
| `"Language"` | `"en"` / `"es"` / `"fr"` | `AppResources.RequestLanguage` | WeatherService, localization |
| Timezone keys | timezone string per city | — | SearchPageModel, WeatherPageModel |

Preferences are accessed directly via `Preferences.Get(key, defaultValue)` or through the typed wrappers in `Helpers/Settings.cs`.

---

## Localization

- Supported languages: **English (en)**, **Spanish (es)**, **French (fr)**
- Resource file: `Resx/AppResources.resx`
- Uses `LocalizationResourceManager` from `Xamarin.CommunityToolkit`
- Language preference changes are applied at runtime (no restart required)

---

## Theming

- Supports **light** and **dark** system themes dynamically
- Theme resource dictionaries defined in `App.xaml`
- `Theme.cs` swaps merged dictionaries at runtime
- `ThemeConfiguration.cs` defines the color palettes for each theme
- `MainActivity.cs` re-applies theme on configuration changes

---

## Key NuGet Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| Xamarin.Forms | 5.0.0.2012 | Cross-platform UI framework |
| Xamarin.Essentials | 1.7.1 | Geolocation, Geocoding, Preferences, FileSystem |
| FreshMvvm | 4.0.1 | MVVM framework + IOC container |
| AutoMapper | 10.1.1 | Object mapping (Root → CityManager) |
| Newtonsoft.Json | 13.0.1 | JSON deserialization of API responses |
| sqlite-net-pcl | 1.8.116 | SQLite database access |
| SQLiteNetExtensions | 2.1.0 | Async ORM relationships |
| Microcharts.Forms | 0.9.5.9 | Rainfall/precipitation line charts |
| Com.Airbnb.Xamarin.Forms.Lottie | 4.0.11 | Animated weather icons |
| Rg.Plugins.Popup | 2.0.0.14 | Modal popup overlays |
| Xamarin.Forms.PancakeView | 2.3.0.759 | Rounded/bordered frames |
| Xamarin.CommunityToolkit | 1.2.0 | Localization, behaviors, converters |
| SkiaSharp.Views.Forms | 2.80.3 | Custom graphics rendering |
| Xamarin.Forms.AnimationNavigation | 2.0.0 | Page transition animations |

---

## CI/CD Pipeline

**File**: `azure-pipelines.yml`

- **Trigger**: pushes to `master`
- **Agent**: `windows-2022`
- **Build configuration**: `Debug`
- **Steps**:
  1. `NuGetToolInstaller` (v4.4.1)
  2. `MSBuild /t:Restore` — restores NuGet packages
  3. `XamarinAndroid` — builds the Android APK
  4. `AndroidSigning` — signing step (currently disabled: `apksign: false`)
  5. `PublishBuildArtifacts` — publishes APK as `drop` artifact

**Local build** requires Visual Studio 2022 with the Xamarin/MAUI workload and the Android SDK installed.

---

## Development Conventions

### Do
- Keep business logic in **PageModels only** — never in page code-behind
- Use `SetProperty<T>()` for all bindable ViewModel properties
- Define service contracts as interfaces in `Services/` — implement platform-specific versions in `MeteoXamarinForms.Android/DependencyServices/`
- Register DependencyService implementations with `[assembly: Dependency(typeof(...))]` attributes
- Use **AutoMapper** for mapping between `Root` (API model) and `CityManager` (persistence model)
- Make all database operations **async** using `SQLiteAsyncConnection`
- Use `Xamarin.Essentials.Preferences` for lightweight key-value settings

### Don't
- Don't put business logic or service calls in `.xaml.cs` code-behind files
- Don't use synchronous SQLite operations — always use async variants
- Don't hardcode UI strings — use `AppResources` for localization
- Don't create platform-specific UI logic in the shared library — use dependency injection instead

### Adding a New Page
1. Create `Pages/MyPage.xaml` + `Pages/MyPage.xaml.cs` (inherits `ContentPage`)
2. Create `PageModels/MyPageModel.cs` (inherits `PageModelBase`)
3. Navigate using `CoreMethods.PushPageModel<MyPageModel>()`
4. FreshMvvm links them by naming convention (`MyPage` ↔ `MyPageModel`)

### Adding a New Platform Service
1. Define interface in `MeteoXamarinForms/Services/IMyService.cs`
2. Implement in `MeteoXamarinForms.Android/DependencyServices/MyServiceAndroid.cs`
3. Register: `[assembly: Dependency(typeof(MyServiceAndroid))]`
4. Consume via `DependencyService.Get<IMyService>()`

---

## Testing

There are currently **no automated tests** in this repository. All verification is done manually by running the app on an Android emulator or device.

---

## Useful References

- [FreshMvvm](https://github.com/rid00z/FreshMvvm)
- [Rg.Plugins.Popup](https://github.com/rotorgames/Rg.Plugins.Popup/wiki)
- [OpenWeatherMap One Call API](https://openweathermap.org/api/one-call-api)
- [SQLiteNetExtensions](https://bitbucket.org/twincoders/sqlite-net-extensions)
- [Lottie for Xamarin](https://xamgirl.com/lottie-animations-step-by-step-in-xamarin-forms/)

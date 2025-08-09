## TimeVisualizer

Console app that:
- Fetches time entries from the provided REST endpoint
- Aggregates total hours per employee
- Outputs an `employees.html` table (rows highlighted when total hours < 100)
- Generates an `employees_pie.png` pie chart with the share of hours per employee

### Prerequisites
- .NET SDK 8.0+

On macOS (Homebrew):
```
brew install --cask dotnet-sdk
sudo ln -s "/usr/local/share/dotnet/dotnet" "/usr/local/bin/dotnet" 2>/dev/null || true
dotnet --info
```

### Run
```
cd TimeVisualizer
dotnet restore
dotnet run --configuration Release
```

Outputs:
- `employees.html` (in the project directory)
- `employees_pie.png` (in the project directory)

### Notes
- The API property `StarTimeUtc` is used as-is (matching the source payload).
- Hours are computed as the difference between `EndTimeUtc` and `StarTimeUtc` in hours.


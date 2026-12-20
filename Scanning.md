
## Scanning Feature

The Scanning feature allows you to automatically cycle through filtered POTA/SOTA spots, tuning your radio to each station for a configurable amount of time. This is useful for monitoring multiple activations or hunting for new parks.

### How to Use Scanning

1. **Filter Your Spots** - Use the filter bar to narrow down the spots you want to scan (e.g., specific mode, band, or region)
2. **Configure Scan Settings** (Optional)
   - Click **CONFIGURATION**
   - Go to the **Scanning** tab
   - Set **Scan Wait Time** (default: 5 seconds) - how long to stay on each station
   - Click **Save**
3. **Start Scanning**
   - Click the **Scan** button in the spot viewer toolbar
   - The button will change to **Stop Scanning** with a different color
   - Your radio will automatically tune to each filtered station
   
### Scanning Behavior

- **Visual Indicators**: As scanning progresses:
  - The selected row will be highlighted
  - The frequency button will change from green to yellow for the current station
  - The top info panel will update with park/activator details
  
- **Automatic Stop Conditions**:
  - Pressing your PTT (Push-To-Talk) will immediately stop scanning
  - Clicking **Stop Scanning** button
  - If filters reduce the list to 1 or 0 stations
  
- **Requirements**:
  - At least 2 filtered spots must be visible
  - The Scan button will be disabled if there are 0 or 1 spots
  
- **Scanning Cycle**: The scanner will continuously loop through all filtered spots until stopped

> [!TIP]
> Use filters effectively to scan only the spots you're interested in. For example:
> - Filter by SSB mode to scan only phone activations
> - Filter by 20m band to scan a specific band
> - Filter by region to scan only US or specific states

> [!NOTE]
> The PTT check runs every 250ms, so scanning will stop almost immediately when you press PTT to make a contact.
Currently, there is only support for logging the trades to CSV files inside the plugin folder. Logging to a SQL database, or viewing the trading history in-game is not yet supported.

## CSV Trade Logging

This feature can be enabled inside the config with the setting `log-trades-to-csv` (default: disabled). When enabled, the plugin logs trades in a CSV format to files inside the folder `trade-logs` inside the plugin folder.

In order to not block the server's main thread with IO operations, the log files are written asynchronously by another thread. Additionally, to further limit IO operations, we log the trades in batches: When a trade takes place, we wait 30-45 seconds (depends on the additional trade merging duration, see below) before we log the trade and any other trades that may have taken place during this duration.

### Data Format

Trades are grouped by date: Each CSV log file collects the trades that took place in a single day. Currently, all date and time information uses the server's local timezone.

The data format of these CSV files may not be fixed. If you write any tools that automatically process these files, be aware that you may have to update your tool whenever the data format changes.

### Item Metadata

By default, to keep the log files smaller, we only log the item types of the items involved in the trades. The setting `log-item-metadata` (default: `false`) enables the additional logging of item metadata, such as for example item display names, lore, etc.

This item metadata is represented in a compact Yaml representation based on Bukkit's item serialization. See [[Item Serialization]] for details.

### Trade Merging

In order to represent the logged trades more compactly, we merge equivalent trades that are triggered in quick succession over a certain period of time into a single record.

By default, we merge successive equal trades for up to 15 seconds, but only if there is no gap larger than 5 seconds between the individual trades. The settings `trade-log-merge-duration-ticks` and `trade-log-next-merge-timeout-ticks` control these parameters. They also allow the trade merging to be disabled. See [[Configuration]] for details.

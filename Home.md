## Demonstration Video

The following YouTube video demonstrates:

  * the `login` action in the “[Login](#login)” section,
  * the `watch_tick_count` action in the “[Replace Watchlist with Hyper SBI 2
    Ranking](#replace-watchlist-with-hyper-sbi-2-ranking)” section,
  * and the `place_long_market_order` action in the “[Place Long Market
    Order](#place-long-market-order)” section.

[![Python-assisted Discretionary Day Trading on Margin using Hyper SBI 2
3.3.0](https://img.youtube.com/vi/e7vmm5BtsKc/0.jpg)](https://www.youtube.com/watch?v=e7vmm5BtsKc)

## Examples

The following are some examples of the configurations in my environment.
Because `trading_assistant.py` will execute anything that is an executable
configuration, you should not use these configurations without understanding
them.

> **Note**: The Hyper SBI 2 settings used here differ from the default
> configuration.

### Startup Script

The following action and options configure the processing of Hyper SBI 2 pre-
and post-startup and during running.

``` ini
[HYPERSBI2 Startup Script]
# Save the customer margin ratios, start the mouse and keyboard listeners and
# the scheduler, and execute the 'login' action in the 'Login' section.
post_start_options = -rlsa login
# Start the mouse and keyboard listeners and the scheduler, and execute the
# 'login' action.
running_options = -lsa login
```

### Actions

#### Login

The following `login` action waits for the “Login” dialog to appear and then
clicks its button. Next, it enters your trading password and authenticates in
the “Pre-authentication of Trading Password” dialog.

``` ini
[HYPERSBI2 Actions]
login = [
    # Wait for and locate the 'Login' button in the region, then click it.
    ('click_widget', 'login.png', '${HYPERSBI2 Geometries:hyper_sbi_2_login}'),
    # Wait for the 'Pre-authentication of Trading Password' dialog.
    ('wait_for_window', '取引パスワードのプレ認証'),
    ('show_window', '取引パスワードのプレ認証'), # Show the dialog.
    # Enter your trading password.
    ('write_string', '${HYPERSBI2 Variables:trading_password}'),
    ('press_key', 'tab'),       # Focus on the 'Acknowledgment' checkbox.
    ('press_key', 'space'),     # Check the checkbox.
    ('press_key', 'tab'),       # Focus on the 'Authenticate' button.
    ('press_key', 'enter'),     # Press the button.
    # Wait for and locate the 'OK' button in the region, then click it.
    ('click_widget', 'ok.png', '${HYPERSBI2 Geometries:hyper_sbi_2_ok}'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Execute the 'save_market_data' action in the 'Save Market Data' section
    # if the current system time is after ${Market Data:closing_time}.
    ('is_trading_day', 'True', [
        ('is_now_after', '${Market Data:closing_time}', 'save_market_data')]),
    ('is_trading_day', 'False', 'save_market_data'),
    # Execute the 'initialize_watchlists_intervals' action in the 'Initialize
    # Watchlists Intervals' section if the current system time is outside
    # ${HYPERSBI2:start_time}-${HYPERSBI2:end_time}.
    ('is_trading_day', 'True', [
        ('is_now_before', '${HYPERSBI2:start_time}',
         'initialize_watchlists_intervals'),
        ('is_now_after', '${HYPERSBI2:end_time}',
         'initialize_watchlists_intervals')]),
    ('is_trading_day', 'False', 'initialize_watchlists_intervals'),
    # Hide the 'Watchlists' window.
    ('hide_window', '${HYPERSBI2 Window Titles:watchlists}'),
    # Hide the 'Notifications' window.
    ('hide_window', '${HYPERSBI2 Window Titles:notifications}'),
    # Execute the 'initialize_chart_intervals' action in the 'Initialize Chart
    # Intervals' section.
    ('execute_action', 'initialize_chart_intervals'),
    # Show the 'Summary' window.
    ('show_window', '${HYPERSBI2 Window Titles:summary}'),
    # Check the 'Skip Confirmation Screen' checkbox if the current system time
    # is before ${HYPERSBI2:end_time}.
    ('is_trading_day', 'True', [
        ('is_now_before', '${HYPERSBI2:end_time}', [
            ('click', '${HYPERSBI2 Geometries:summary_new_order}'),
            ('click',
             '${HYPERSBI2 Geometries:summary_skip_confirmation_screen}'),
            ('back_to',)])]),
    # Open the 'News' window if the current system time is before the open.
    ('is_trading_day', 'True', [
        ('is_now_before', '${Market Data:opening_time}', [
            ('press_hotkeys', 'ctrl, n')])]),
    # Execute the 'start_manual_recording' action in the 'Start and Stop Manual
    # Recording' section if a recording is not already in progress within
    # 08:50:00-${HYPERSBI2:end_time}. This serves as a fallback if the
    # 'start_trading_recording' schedule fails to start the recording.
    ('is_now_after', '08:50:00', [
        ('is_now_before', '${HYPERSBI2:end_time}', 'start_manual_recording')]),
    ('show_hide_indicator',)]   # Show the indicator.
```

#### Save Market Data

The following `save_market_data` action opens the “Tick Count” ranking for the
Prime Market and exports it to a CSV file.

> **Note**: This action uses the `copy_symbols_from_column` command in the
> `open_tick_count_ranking_copy_symbols` action only to wait until the
> securities codes appear in the ranking. It does not use them.

``` ini
[HYPERSBI2 Actions]
save_market_data = [
    # Archive today's existing market data files before exporting the current
    # ranking to a CSV file.
    ('archive_market_data',),
    # Execute the 'open_tick_count_ranking_copy_symbols' action in the 'Open
    # Tick Count Ranking and Copy Securities Codes' section.
    ('execute_action', 'open_tick_count_ranking_copy_symbols'),
    # Click the 'CSV Export' button.
    ('click', '${HYPERSBI2 Geometries:rankings_csv_export}'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    ('press_key', 'enter'),       # Press the 'Save' button.
    ('sleep', '0.8'),             # Sleep for 0.8 seconds.
    ('press_hotkeys', 'alt, f4')] # Close the window.
```

#### Initialize Watchlists Intervals

The following `initialize_watchlists_intervals` action initializes the chart
intervals for the “Watchlists” window.

``` ini
[HYPERSBI2 Actions]
initialize_watchlists_intervals = [
    # Show the 'Watchlists' window.
    ('show_window', '${HYPERSBI2 Window Titles:watchlists}'),
    # Select the 'Tile' view.
    ('click', '${HYPERSBI2 Geometries:watchlists_tile}'),
    ('press_key', 'tab, 11'),   # Focus on the 'Chart' button.
    ('press_key', 'space'),     # Press the button.
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'home'),      # Select the 'Tick' time frame.
    ('press_key', 'down'),      # Select the '1-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '2-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '3-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '4-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '5-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '6-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '10-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '12-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '15-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '20-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '30-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the '1-hour' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the 'Session' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_3}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'down'),      # Select the 'Daily' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:watchlists_chart_interval_5}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:watchlists_time_frame}'),
    ('press_key', 'home'),      # Select the 'Tick' time frame.
    ('press_key', 'down, 5'),   # Select the '5-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('back_to',),          # Return the mouse pointer to its previous position.
    ('sleep', '0.2')]      # Sleep for 0.2 seconds.
```

#### Initialize Chart Intervals

The following `initialize_chart_intervals` action initializes the chart
intervals for the “Chart” window.

``` ini
[HYPERSBI2 Actions]
initialize_chart_intervals = [
    # Show the 'Chart' window.
    ('show_window', '${HYPERSBI2 Window Titles:chart}', '2'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'home'),      # Select the 'Tick' time frame.
    ('press_key', 'down, 7'),   # Select the '10-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_7}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the '12-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_7}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the '15-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_7}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the '20-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_7}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the '30-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_7}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the '1-hour' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_6}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the 'Session' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Select the '100-bars' chart interval.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval_4}'),
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Select the 'Daily' time frame.
    ('press_key', 'enter'),     # Close the menu.
    # Open the chart interval drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_chart_interval}'),
    ('press_key', 'down, 4'),   # Select the '100-bars' chart interval.
    ('press_key', 'enter'),     # Close the menu.
    # Open the time frame drop-down menu.
    ('click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'home'),      # Select the 'Tick' time frame.
    ('press_key', 'down, 5'),   # Select the '5-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Replace Watchlist with Hyper SBI 2 Ranking

The following `watch_tick_count` action replaces the stocks in the “Watchlists”
window with new ones recognized in the “Rankings” window.

> **Note**: Text recognition by Tesseract is not as accurate as the saved
> market data in the “[Save Market Data](#save-market-data)” section.

``` ini
[HYPERSBI2 Actions]
watch_tick_count = [
    # Show the 'Watchlists' window.
    ('show_window', '${HYPERSBI2 Window Titles:watchlists}'),
    # Execute the 'open_tick_count_ranking_copy_symbols' action in the 'Open
    # Tick Count Ranking and Copy Securities Codes' section.
    ('execute_action', 'open_tick_count_ranking_copy_symbols'),
    ('press_hotkeys', 'alt, f4'), # Close the window.
    ('sleep', '0.2'),             # Sleep for 0.2 seconds.
    # Select the second watchlist.
    ('click', '${HYPERSBI2 Geometries:watchlists_second_watchlist}'),
    # Select the 'List' view.
    ('click', '${HYPERSBI2 Geometries:watchlists_list}'),
    ('press_key', 'tab, 3'),      # Focus on the stock list pane.
    ('press_hotkeys', 'ctrl, a'), # Select all stocks.
    ('press_key', 'del'),         # Delete them.
    ('sleep', '0.6'),             # Sleep for 0.6 seconds.
    ('press_hotkeys', 'ctrl, v'), # Paste the securities codes copied above.
    ('press_key', 'enter'),       # Confirm the registration.
    ('sleep', '0.6'),             # Sleep for 0.6 seconds.
    # Select the 'Tile' view.
    ('click', '${HYPERSBI2 Geometries:watchlists_tile}'),
    ('press_key', 'tab, 11'),   # Focus on the 'Chart' button.
    ('press_key', 'space'),     # Press the button.
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Place Long Market Order

The following `place_long_market_order` action prepares a long market order for
the maximum number of shares and waits for user confirmation. Once the order is
filled, it prepares a sell market order for repayment.

``` ini
[HYPERSBI2 Actions]
place_long_market_order = [
    # Execute the 'prepare_order_entry' sub-action in the 'Prepare Order Entry'
    # section.
    ('execute_action', 'prepare_order_entry'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    # Click the 'Market Order' button.
    ('click', '${HYPERSBI2 Geometries:summary_market_order_long}'),
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.
    ('write_share_size',),           # Enter the calculated share size.
    ('press_key', 'tab, 4'),         # Focus on the 'Buy Order' button.
    # Speak to confirm that the long market order is ready.
    ('speak_text', 'Long market order.'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Wait for a 'Space' key press and speak a countdown until the next
    # 1-minute candle close. If the 'Esc' key is pressed, remove the focus from
    # the button.
    ('wait_for_key_count_down', 'space', [
        ('press_hotkeys', 'shift, tab')]),
    # Wait for the order execution. If the 'Esc' key is pressed, execute the
    # sub-action below.
    ('wait_for_price', '${HYPERSBI2 Geometries:summary_order_execution_long}',
     'prepare_to_close_long_position'),

    # Execute the 'prepare_to_close_long_position' sub-action in the 'Prepare
    # to Close Long Position' section.
    ('execute_action', 'prepare_to_close_long_position')]
```

#### Place Long Limit Order

The following `place_long_limit_order` action prepares and places a long limit
order for the maximum number of shares at the target price copied from an
existing price alert. Once the order is filled, it prepares a sell market order
for repayment.

``` ini
[HYPERSBI2 Actions]
place_long_limit_order = [
    # Execute the 'copy_target_price' sub-action in the 'Copy Target Price'
    # section.
    ('execute_action', 'copy_target_price'),
    # Execute the 'prepare_order_entry' sub-action in the 'Prepare Order Entry'
    # section.
    ('execute_action', 'prepare_order_entry'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    # Click the 'Limit Order' button.
    ('click', '${HYPERSBI2 Geometries:summary_limit_order_long}'),
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.
    ('write_share_size',),           # Enter the calculated share size.
    ('press_key', 'tab, 2'),         # Focus on the 'Limit Price' text box.
    ('press_hotkeys', 'ctrl, v'),    # Paste the target price copied above.
    # Round down the price to a valid tick size using floor rounding.
    ('press_key', 'down'),
    ('press_key', 'tab, 4'),    # Focus on the 'Buy Order' button.
    ('press_key', 'space'),     # Place the stop market order.
    # Speak to confirm that the long market order is ready.
    ('speak_text', 'Long limit order.'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Wait for the order execution. If the 'Esc' key is pressed, execute the
    # 'cancel_all_orders_prepare_to_close_long_position' sub-action in the
    # 'Cancel All Orders or Prepare to Close Long Position' section.
    ('wait_for_price', '${HYPERSBI2 Geometries:summary_order_execution_long}',
     'cancel_all_orders_prepare_to_close_long_position'),

    # Execute the 'prepare_to_close_long_position' sub-action in the 'Prepare
    # to Close Long Position' section.
    ('execute_action', 'prepare_to_close_long_position')]
```

#### Place Long Stop Market Order

The following `place_long_stop_market_order` action prepares and places a long
stop market order for the maximum number of shares at the target price copied
from an existing price alert. Once the order is triggered and filled, it
prepares a sell market order for repayment.

``` ini
[HYPERSBI2 Actions]
place_long_stop_market_order = [
    # Execute the 'copy_target_price' sub-action in the 'Copy Target Price'
    # section.
    ('execute_action', 'copy_target_price'),
    # Execute the 'prepare_order_entry' sub-action in the 'Prepare Order Entry'
    # section.
    ('execute_action', 'prepare_order_entry'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    # Click the 'To Stop Order' button.
    ('click', '${HYPERSBI2 Geometries:summary_to_stop_order_long}'),
    ('press_key', 'tab'),         # Focus on the 'Stop Price' text box.
    ('press_hotkeys', 'ctrl, v'), # Paste the target price copied above.
    # Round up the price to a valid tick size using ceiling rounding.
    ('press_key', 'up'),
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.
    ('write_share_size',),           # Enter the calculated share size.
    # Execute the 'place_stop_market_order' sub-action in the 'Place Stop
    # Market Order' section.
    ('execute_action', 'place_stop_market_order'),
    # Speak to confirm the placement of the long stop market order.
    ('speak_text', 'Long stop market order.'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Wait for the order execution. If the 'Esc' key is pressed, execute the
    # 'cancel_all_orders_prepare_to_close_long_position' sub-action in the
    # 'Cancel All Orders or Prepare to Close Long Position' section.
    ('wait_for_price', '${HYPERSBI2 Geometries:summary_order_execution_long}',
     'cancel_all_orders_prepare_to_close_long_position'),

    # Execute the 'prepare_to_close_long_position' sub-action in the 'Prepare
    # to Close Long Position' section.
    ('execute_action', 'prepare_to_close_long_position')]
```

### Sub-actions

#### Open Tick Count Ranking and Copy Securities Codes

The following `open_tick_count_ranking_copy_symbols` sub-action opens the
“Rankings” window, selects the “Tick Count” ranking, filters it to the Prime
Market, and copies the securities codes to the clipboard.

``` ini
open_tick_count_ranking_copy_symbols = [
    ('press_hotkeys', 'ctrl, 7'), # Open the 'Rankings' window.
    # Wait for the window.
    ('wait_for_window', '${HYPERSBI2 Window Titles:rankings}'),
    # Show the window.
    ('show_window', '${HYPERSBI2 Window Titles:rankings}'),
    # Select the 'Rankings' tab.
    ('click', '${HYPERSBI2 Geometries:rankings_rankings}'),
    # Select the 'Tick Count' ranking.
    ('click', '${HYPERSBI2 Geometries:rankings_tick_count}'),
    # Click the 'Prime Market' button.
    ('click', '${HYPERSBI2 Geometries:rankings_prime_market}'),
    # Recognize an alphanumeric column in the region, then copy the securities
    # codes to the clipboard.
    ('copy_symbols_from_column',
     '${HYPERSBI2 Geometries:rankings_alphanumeric_column}')]
```

#### Prepare Order Entry

The following `prepare_order_entry` sub-action gathers trading information and
enforces risk controls.

``` ini
[HYPERSBI2 Actions]
prepare_order_entry = [
    # Show the 'Summary' window.
    ('show_window', '${HYPERSBI2 Window Titles:summary}'),
    # Select the 'New Order' tab.
    ('click', '${HYPERSBI2 Geometries:summary_new_order}'),
    # Get the securities code from the 'Summary' window.
    ('get_symbol', '${HYPERSBI2 Window Titles:summary}'),
    # Recognize the cash balance on the 'Summary' window.
    ('get_cash_balance',),
    # Check if the loss has reached the daily loss limit. If it has, speak the
    # alert text and exit.
    ('check_daily_loss_limit', 'Daily loss limit hit.'),
    # Check if the current number of trades for the day exceeds the maximum
    # daily number of trades. If it does, speak the alert text and exit.
    ('check_maximum_daily_number_of_trades',
     'Maximum daily number of trades exceeded.')]
```

#### Copy Target Price

The following `copy_target_price` sub-action retrieves the target price from
the alert settings and copies it to the clipboard.

> **Note**: Pressing the `Tab` key multiple times may fail to focus on the
> “Target Price” text box, causing the clipboard to retain an outdated value.
> An incorrect target price could result in unintended order execution.

``` ini
[HYPERSBI2 Actions]
copy_target_price = [
    ('press_hotkeys', 'ctrl, g'), # Open the 'Notifications' window.
    # Wait for the window.
    ('wait_for_window', '${HYPERSBI2 Window Titles:notifications}'),
    # Show the window.
    ('show_window', '${HYPERSBI2 Window Titles:notifications}'),
    # Select the 'Alert List' tab.
    ('click', '${HYPERSBI2 Geometries:notifications_alert_list}'),
    # Click the 'Change' button.
    ('click', '${HYPERSBI2 Geometries:notifications_change}'),
    # Wait for the 'Edit Alert Settings' dialog.
    ('wait_for_window', 'アラート設定編集', [
        ('hide_window', '${HYPERSBI2 Window Titles:notifications}'),
        ('back_to',)]),
    ('show_window', 'アラート設定編集'), # Show the dialog.
    # Click the 'Target Price' text box.
    ('click', '${HYPERSBI2 Geometries:edit_alert_settings_target_price}'),
    ('press_hotkeys', 'ctrl, a'), # Select the existing value.
    ('press_hotkeys', 'ctrl, c'), # Copy the target price.
    ('press_hotkeys', 'alt, f4'), # Close the dialog.
    # Click the 'Delete' button.
    ('click', '${HYPERSBI2 Geometries:edit_alert_settings_delete}'),
    # Hide the window.
    ('hide_window', '${HYPERSBI2 Window Titles:notifications}'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Place Stop Market Order

The following `place_stop_market_order` sub-action places a stop market order
and switches to the standard order screen.

``` ini
[HYPERSBI2 Actions]
place_stop_market_order = [
    # Click the 'Market Order' button.
    ('click', '${HYPERSBI2 Geometries:summary_market_order_stop}'),
    ('press_key', 'tab, 3'), # Focus on the 'Buy Order' or 'Sell Order' button.
    ('press_key', 'space'),  # Place the stop market order.
    # Click the 'To Standard Order' button.
    ('click', '${HYPERSBI2 Geometries:summary_to_regular_order}')]
```

#### Prepare to Close Long Position

The following `prepare_to_close_long_position` sub-action prepares to close the
long position.

``` ini
[HYPERSBI2 Actions]
prepare_to_close_long_position = [
    # Select the 'Sell to Close' tab.
    ('click', '${HYPERSBI2 Geometries:summary_sell_to_close}'),
    # Execute the 'prepare_to_close_position' sub-action in the 'Prepare to
    # Close Position' section.
    ('execute_action', 'prepare_to_close_position')]
```

#### Prepare to Close Position

The following `prepare_to_close_position` sub-action prepares and confirms
readiness for a closing market order.

``` ini
[HYPERSBI2 Actions]
prepare_to_close_position = [
    # Execute the 'prepare_market_close_order' sub-action in the 'Prepare
    # Market Close Order' section.
    ('execute_action', 'prepare_market_close_order'),
    ('count_trades', '-10.0'),  # Count the number of trades for the day.
    # Speak the number above and notify you of the readiness for the closing
    # market order.
    ('speak_config', 'HYPERSBI2 Variables', 'current_number_of_trades'),
    # Wait for a 'Space' key press and speak a countdown until the next
    # 1-minute candle close.
    ('wait_for_key_count_down', 'space')]
```

#### Prepare Market Close Order

The following `prepare_market_close_order` sub-action performs the minimum UI
operations required to prepare a market order to close the current position.

``` ini
[HYPERSBI2 Actions]
prepare_market_close_order = [
    # Click the 'All Shares' button.
    ('click', '${HYPERSBI2 Geometries:summary_all_shares}'),
    # Click the 'Market Order' button.
    ('click', '${HYPERSBI2 Geometries:summary_market_order_close}'),
    ('press_key', 'tab, 5'), # Focus on the 'Sell Order' or 'Buy Order' button.
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Cancel All Orders or Prepare to Close Long Position (In Progress)

The following `cancel_all_orders_prepare_to_close_long_position` sub-action
cancels all pending orders or prepares to close the long position.

``` ini
[HYPERSBI2 Actions]
cancel_all_orders_prepare_to_close_long_position = [
    # Execute the 'cancel_all_orders' sub-action in the 'Cancel All Orders'
    # section. If the order has already been executed, it harmlessly clicks
    # inactive buttons.
    ('execute_action', 'cancel_all_orders'),
    # Select the 'Sell to Close' tab.
    ('click', '${HYPERSBI2 Geometries:summary_sell_to_close}'),
    # Execute the 'prepare_market_close_order' sub-action in the 'Prepare
    # Market Close Order' section. If the order has already been canceled, it
    # harmlessly clicks inactive buttons.
    ('execute_action', 'prepare_market_close_order')]
```

#### Cancel All Orders

The following `cancel_all_orders` sub-action cancels all pending orders.

``` ini
[HYPERSBI2 Actions]
cancel_all_orders = [
    # Select the 'Cancel' tab.
    ('click', '${HYPERSBI2 Geometries:summary_cancel}'),
    # Click the 'Cancel All' button.
    ('click', '${HYPERSBI2 Geometries:summary_cancel_all}'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

### Input Map

The following input map maps mouse buttons and keyboard keys to actions.

> **Note**: I assigned the `place_long_limit_order` action in the “[Place Long
> Limit Order](#place-long-limit-order)” section and the
> `place_long_stop_market_order` action in the “[Place Long Stop Market
> Order](#place-long-stop-market-order)” section—and their inverses—to the
> right-side function keys because I use my left hand to set an alert with the
> mouse.

``` ini
[HYPERSBI2]
input_map = {
    'left': '',                 # The left button is used to click widgets.
    # Execute the 'show_hide_watchlists' action below. The middle button also
    # toggles between prices and price changes in the order books.
    'middle': 'show_hide_watchlists',
    'right': '',                # The right button is used for context menus.
    'x1': '',
    'x2': '',
    # Execute the inverse of the action below.
    'f1': 'place_short_market_order',
    # Execute the 'place_long_market_order' action in the 'Place Long Market
    # Order' section.
    'f2': 'place_long_market_order',
    'f3': 'update_chart',     # Execute the 'update_chart' action below.
    # Execute the 'show_hide_indicator' action below.
    'f4': 'show_hide_indicator',
    # Execute the 'show_hide_watchlists' action below.
    'f5': 'show_hide_watchlists',
    # Execute the 'watch_tick_count' action in the 'Replace Watchlist with
    # Hyper SBI 2 Ranking' section.
    'f6': 'watch_tick_count',
    # Execute the 'decrease_chart_time_frame' action below.
    'f7': 'decrease_chart_time_frame',
    # Execute the 'increase_chart_time_frame' action below.
    'f8': 'increase_chart_time_frame',
    # Execute the inverse of the action below.
    'f9': 'place_short_limit_order',
    # Execute the 'place_long_limit_order' action in the 'Place Long Limit
    # Order' section.
    'f10': 'place_long_limit_order',
    # Execute the inverse of the action below.
    'f11': 'place_short_stop_market_order',
    # Execute the 'place_long_stop_market_order' action in the 'Place Long Stop
    # Market Order' section.
    'f12': 'place_long_stop_market_order'}

[HYPERSBI2 Actions]
update_chart = [
    # Show the 'Chart' window.
    ('show_window', '${HYPERSBI2 Window Titles:chart}', '2'),
    # Click the 'Update' button.
    ('click', '${HYPERSBI2 Geometries:chart_update}'),
    # Click the 'Update' button.
    ('click', '${HYPERSBI2 Geometries:chart_update_2}'),
    # Show the 'Summary' window.
    ('show_window', '${HYPERSBI2 Window Titles:summary}'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
show_hide_indicator = [
    ('show_hide_indicator',)]   # Show or hide the indicator.
show_hide_watchlists = [
    # Show or hide the 'Watchlists' window.
    ('show_hide_window', '${HYPERSBI2 Window Titles:watchlists}')]
decrease_chart_time_frame = [
    # Show the 'Chart' window.
    ('show_window', '${HYPERSBI2 Window Titles:chart}', '2'),
    # Focus on the time frame drop-down menu.
    ('right_click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'up'),        # Decrease the chart time frame.
    # Show the 'Summary' window.
    ('show_window', '${HYPERSBI2 Window Titles:summary}'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
increase_chart_time_frame = [
    # Show the 'Chart' window.
    ('show_window', '${HYPERSBI2 Window Titles:chart}', '2'),
    # Focus on the time frame drop-down menu.
    ('right_click', '${HYPERSBI2 Geometries:chart_time_frame}'),
    ('press_key', 'down'),      # Increase the chart time frame.
    # Show the 'Summary' window.
    ('show_window', '${HYPERSBI2 Window Titles:summary}'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

### Schedules

#### Start and Stop Manual Recording

The following actions and schedules start and stop manual recording of a
screencast using Nvidia ShadowPlay.

``` ini
[HYPERSBI2 Actions]
start_manual_recording = [
    # Start a new recording if one is not already in progress.
    ('is_trading_day', 'True', [
        ('is_recording', 'False', [
            ('press_hotkeys', 'alt, f9'),
            ('sleep', '2'),
            ('is_recording', 'False', [
                ('speak_text', 'Not recording.')])])])]
create_opening_chapter = [
    # Write the 'Opening' chapter section for FFmpeg metadata.
    ('write_chapter', 'Opening', 'Pre-market')]
create_midday_break_chapter = [
    # Write the 'Midday Break' chapter section for FFmpeg metadata.
    ('write_chapter', 'Midday Break')]
create_reopening_chapter = [
    # Write the 'Reopening' chapter section for FFmpeg metadata.
    ('write_chapter', 'Reopening')]
stop_manual_recording = [
    # Stop a recording if one is currently in progress.
    ('is_recording', 'True', [
        ('press_hotkeys', 'alt, f9')])]

[HYPERSBI2 Schedules]
# Trigger the 'start_manual_recording' action at 08:50:00.
start_trading_recording = ('08:50:00', 'start_manual_recording')
# Trigger the 'create_opening_chapter' action at the open.
start_opening_chapter = ('${Market Data:opening_time}',
                         'create_opening_chapter')
# Trigger the 'create_midday_break_chapter' action at the open.
start_midday_break_chapter = ('${Market Data:midday_break_time}',
                              'create_midday_break_chapter')
# Trigger the 'create_reopening_chapter' action at the open.
start_reopening_chapter = ('${Market Data:reopening_time}',
                           'create_reopening_chapter')
# Trigger the 'stop_manual_recording' action at ${HYPERSBI2:end_time}.
stop_trading_recording = ('${HYPERSBI2:end_time}', 'stop_manual_recording')
```

#### Speak CPU Utilization

The following action and schedule calculate CPU utilization and speak it.

``` ini
[HYPERSBI2 Actions]
speak_cpu_utilization = [
    # Calculate CPU utilization for 1 second and speak it.
    ('is_trading_day', 'True', [
        ('speak_cpu_utilization', '1')])]

[HYPERSBI2 Schedules]
# Trigger the 'speak_cpu_utilization' action at 08:50:10.
speak_cpu_utilization = ('08:50:10', 'speak_cpu_utilization')
```

#### Speak Seconds and Minutes Relative to Key Market Times

The following actions and schedules speak:
  * seconds until the open, midday break, reopen, and close
  * minutes since the open or since each five-minute mark

``` ini
[HYPERSBI2 Actions]
speak_seconds_until_open = [
    # Speak seconds until the open.
    ('is_trading_day', 'True', [
        ('speak_seconds_until_time', '${Market Data:opening_time}')])]
speak_seconds_until_midday_break = [
    # Speak seconds until the midday break.
    ('is_trading_day', 'True', [
        ('speak_seconds_until_time', '${Market Data:midday_break_time}')])]
speak_seconds_until_reopen = [
    # Speak seconds until the reopen.
    ('is_trading_day', 'True', [
        ('speak_seconds_until_time', '${Market Data:reopening_time}')])]
speak_seconds_until_last_order = [
    # Speak seconds until the close.
    ('is_trading_day', 'True', [
        ('speak_seconds_until_time', '${Market Data:last_order_time}')])]

speak_minutes_since_hour = [
    # Speak minutes since the hour.
    ('is_trading_day', 'True', [
        ('speak_minutes_since_hour',)])]

[HYPERSBI2 Schedules]
# Trigger the 'speak_seconds_until_open' action at 08:59:00.
speak_60_seconds_until_open = ('08:59:00', 'speak_seconds_until_open')
# Trigger the 'speak_seconds_until_open' action at 08:59:30.
speak_30_seconds_until_open = ('08:59:30', 'speak_seconds_until_open')
# Trigger the 'speak_seconds_until_midday_break' action at 11:29:00.
speak_60_seconds_until_midday_break = ('11:29:00',
                                       'speak_seconds_until_midday_break')
# Trigger the 'speak_seconds_until_reopen' action at 12:29:00.
speak_60_seconds_until_reopen = ('12:29:00', 'speak_seconds_until_reopen')
# Trigger the 'speak_seconds_until_reopen' action at 12:29:30.
speak_30_seconds_until_reopen = ('12:29:30', 'speak_seconds_until_reopen')
# Trigger the 'speak_seconds_until_last_order' action at 15:24:00.
speak_60_seconds_until_last_order = ('15:24:00',
                                     'speak_seconds_until_last_order')

# Trigger the 'speak_minutes_since_hour' action 10 seconds before each 5-minute
# candle.
speak_5_minutes_since_9 = ('09:04:50', 'speak_minutes_since_hour')
speak_10_minutes_since_9 = ('09:09:50', 'speak_minutes_since_hour')
speak_15_minutes_since_9 = ('09:14:50', 'speak_minutes_since_hour')
speak_20_minutes_since_9 = ('09:19:50', 'speak_minutes_since_hour')
speak_25_minutes_since_9 = ('09:24:50', 'speak_minutes_since_hour')
speak_30_minutes_since_9 = ('09:29:50', 'speak_minutes_since_hour')
speak_35_minutes_since_9 = ('09:34:50', 'speak_minutes_since_hour')
speak_40_minutes_since_9 = ('09:39:50', 'speak_minutes_since_hour')
speak_45_minutes_since_9 = ('09:44:50', 'speak_minutes_since_hour')
speak_50_minutes_since_9 = ('09:49:50', 'speak_minutes_since_hour')
speak_55_minutes_since_9 = ('09:54:50', 'speak_minutes_since_hour')
speak_0_minutes_since_10 = ('09:59:50', 'speak_minutes_since_hour')
speak_5_minutes_since_10 = ('10:04:50', 'speak_minutes_since_hour')
speak_10_minutes_since_10 = ('10:09:50', 'speak_minutes_since_hour')
speak_15_minutes_since_10 = ('10:14:50', 'speak_minutes_since_hour')
speak_20_minutes_since_10 = ('10:19:50', 'speak_minutes_since_hour')
speak_25_minutes_since_10 = ('10:24:50', 'speak_minutes_since_hour')
speak_30_minutes_since_10 = ('10:29:50', 'speak_minutes_since_hour')
speak_35_minutes_since_10 = ('10:34:50', 'speak_minutes_since_hour')
speak_40_minutes_since_10 = ('10:39:50', 'speak_minutes_since_hour')
speak_45_minutes_since_10 = ('10:44:50', 'speak_minutes_since_hour')
speak_50_minutes_since_10 = ('10:49:50', 'speak_minutes_since_hour')
speak_55_minutes_since_10 = ('10:54:50', 'speak_minutes_since_hour')
speak_0_minutes_since_11 = ('10:59:50', 'speak_minutes_since_hour')
speak_5_minutes_since_11 = ('11:04:50', 'speak_minutes_since_hour')
speak_10_minutes_since_11 = ('11:09:50', 'speak_minutes_since_hour')
speak_15_minutes_since_11 = ('11:14:50', 'speak_minutes_since_hour')
speak_20_minutes_since_11 = ('11:19:50', 'speak_minutes_since_hour')
speak_25_minutes_since_11 = ('11:24:50', 'speak_minutes_since_hour')

# Trigger the 'speak_minutes_since_hour' action 10 seconds before each 3-minute
# candle, excluding minutes that are multiples of 15.
speak_3_minutes_since_9 = ('09:02:50', 'speak_minutes_since_hour')
speak_6_minutes_since_9 = ('09:05:50', 'speak_minutes_since_hour')
speak_9_minutes_since_9 = ('09:08:50', 'speak_minutes_since_hour')
speak_12_minutes_since_9 = ('09:11:50', 'speak_minutes_since_hour')
speak_18_minutes_since_9 = ('09:17:50', 'speak_minutes_since_hour')
speak_21_minutes_since_9 = ('09:20:50', 'speak_minutes_since_hour')
speak_24_minutes_since_9 = ('09:23:50', 'speak_minutes_since_hour')
speak_27_minutes_since_9 = ('09:26:50', 'speak_minutes_since_hour')
speak_33_minutes_since_9 = ('09:32:50', 'speak_minutes_since_hour')
speak_36_minutes_since_9 = ('09:35:50', 'speak_minutes_since_hour')
speak_39_minutes_since_9 = ('09:38:50', 'speak_minutes_since_hour')
speak_42_minutes_since_9 = ('09:41:50', 'speak_minutes_since_hour')
speak_48_minutes_since_9 = ('09:47:50', 'speak_minutes_since_hour')
speak_51_minutes_since_9 = ('09:50:50', 'speak_minutes_since_hour')
speak_54_minutes_since_9 = ('09:53:50', 'speak_minutes_since_hour')
speak_57_minutes_since_9 = ('09:56:50', 'speak_minutes_since_hour')
speak_3_minutes_since_10 = ('10:02:50', 'speak_minutes_since_hour')
speak_6_minutes_since_10 = ('10:05:50', 'speak_minutes_since_hour')
speak_9_minutes_since_10 = ('10:08:50', 'speak_minutes_since_hour')
speak_12_minutes_since_10 = ('10:11:50', 'speak_minutes_since_hour')
speak_18_minutes_since_10 = ('10:17:50', 'speak_minutes_since_hour')
speak_21_minutes_since_10 = ('10:20:50', 'speak_minutes_since_hour')
speak_24_minutes_since_10 = ('10:23:50', 'speak_minutes_since_hour')
speak_27_minutes_since_10 = ('10:26:50', 'speak_minutes_since_hour')
speak_33_minutes_since_10 = ('10:32:50', 'speak_minutes_since_hour')
speak_36_minutes_since_10 = ('10:35:50', 'speak_minutes_since_hour')
speak_39_minutes_since_10 = ('10:38:50', 'speak_minutes_since_hour')
speak_42_minutes_since_10 = ('10:41:50', 'speak_minutes_since_hour')
speak_48_minutes_since_10 = ('10:47:50', 'speak_minutes_since_hour')
speak_51_minutes_since_10 = ('10:50:50', 'speak_minutes_since_hour')
speak_54_minutes_since_10 = ('10:53:50', 'speak_minutes_since_hour')
speak_57_minutes_since_10 = ('10:56:50', 'speak_minutes_since_hour')
speak_3_minutes_since_11 = ('11:02:50', 'speak_minutes_since_hour')
speak_6_minutes_since_11 = ('11:05:50', 'speak_minutes_since_hour')
speak_9_minutes_since_11 = ('11:08:50', 'speak_minutes_since_hour')
speak_12_minutes_since_11 = ('11:11:50', 'speak_minutes_since_hour')
speak_18_minutes_since_11 = ('11:17:50', 'speak_minutes_since_hour')
speak_21_minutes_since_11 = ('11:20:50', 'speak_minutes_since_hour')
speak_24_minutes_since_11 = ('11:23:50', 'speak_minutes_since_hour')
speak_27_minutes_since_11 = ('11:26:50', 'speak_minutes_since_hour')
```

### UI Element Geometries

The actions in the “[Actions](#actions)”, “[Sub-actions](#sub-actions)”, and
“[Input Map](#input-map)” sections use the following variables, which define UI
element coordinates and geometries. Each variable name follows the
`WINDOW_ELEMENT[_SPECIFIER]` naming convention and represents either a
coordinate (`X, Y`) or a geometry (`X, Y, WIDTH, HEIGHT[, INDEX]`).

> **Note**: These examples were tested in a 1080p resolution environment with a
> maximized “Watchlists” window, a left-snapped “Summary” window, and a
> right-snapped “Chart” window.

``` ini
[HYPERSBI2 Geometries]
chart_chart_interval = 1665, 76
chart_chart_interval_4 = 1416, 76
chart_chart_interval_6 = 1516, 76
chart_chart_interval_7 = 1566, 76
chart_time_frame = 1121, 76
chart_update = 1862, 48
chart_update_2 = 1862, 573
edit_alert_settings_delete = 922, 170
edit_alert_settings_target_price = 142, 172
hyper_sbi_2_login = 749, 309, 402, 384
hyper_sbi_2_ok = 783, 442, 334, 118
notifications_alert_list = 60, 75
notifications_change = 885, 170
rankings_alphanumeric_column = 331, 152, 63, 661
rankings_csv_export = 1858, 112
rankings_prime_market = 310, 63
rankings_rankings = 38, 39
rankings_tick_count = 88, 311
summary_all_shares = 636, 859
summary_cancel = 567, 727
summary_cancel_all = 221, 998
summary_limit_order_long = 465, 818
summary_market_order_close = 470, 932
summary_market_order_long = 499, 818
summary_market_order_stop = 456, 818
summary_new_order = 231, 727
summary_order_execution_long = 341, 952, 118, 20, 0
summary_sell_to_close = 315, 727
summary_skip_confirmation_screen = 278, 838
summary_to_regular_order = 235, 796
summary_to_stop_order_long = 481, 797
watchlists_chart_interval_3 = 781, 89
watchlists_chart_interval_5 = 881, 89
watchlists_chart_interval_6 = 931, 89
watchlists_list = 1622, 41
watchlists_second_watchlist = 41, 115
watchlists_tile = 1682, 41
watchlists_time_frame = 611, 89
```

## Examples

The following are some examples of the configurations in my environment.
Because `trading_assistant.py` will execute anything that is an executable
configuration, you should not use these configurations without understanding
them.

> **Note**: I tested these examples in the environment with 1080p resolution,
> the maximized “Watchlists” window, the left-snapped “Summary” window, and the
> right-snapped “Chart” window. Additionally, my Hyper SBI 2 settings differ
> from the default settings.

### Startup Script

The following action and options configure the processing of Hyper SBI 2 pre-
and post-startup and during running.

``` ini
[HYPERSBI2 Startup Script]
# Save the customer margin ratios and the previous market data, start the mouse
# and keyboard listeners and the scheduler, and execute the 'login' action in
# the 'Login' section.
post_start_options = -rdlsa login
# Start the mouse and keyboard listeners and the scheduler, and execute the
# 'login' action.
running_options = -lsa login
```

### Actions

#### Login

The following `login` action waits for the “Login” dialog box to appear and
then clicks its button. Next, it enters your trading password and authenticates
in the “Pre-authentication of Trading Password” dialog box.

``` ini
[HYPERSBI2 Actions]
login = [
    # Wait for and locate the 'Login' button in the region, then click it.
    ('click_widget', 'login.png', '749, 309, 402, 384'),
    # Wait for the 'Pre-authentication of Trading Password' dialog box.
    ('wait_for_window', '取引パスワードのプレ認証'),
    ('show_window', '取引パスワードのプレ認証'), # Show the dialog box.
    ('write_string', 'TRADING_PASSWORD'), # Enter your trading password.
    ('press_key', 'tab'),            # Focus on the 'Acknowledgment' checkbox.
    ('press_key', 'space'),          # Check the checkbox.
    ('press_key', 'tab'),            # Focus on the 'Authenticate' button.
    ('press_key', 'enter'),          # Press the button.
    # Wait for and locate the 'OK' button in the region, then click it.
    ('click_widget', 'ok.png', '783, 442, 334, 118'),
    # Return the mouse pointer to its previous position.
    ('back_to',),
    # Execute the 'initialize_watchlists_intervals' action in the 'Initialize
    # Watchlists Intervals' section if the current system time is outside
    # ${HYPERSBI2:start_time}-${HYPERSBI2:end_time}.
    ('is_trading_day', 'True', [
        ('is_now_before', '${HYPERSBI2:start_time}',
         'initialize_watchlists_intervals'),
        ('is_now_after', '${HYPERSBI2:end_time}',
         'initialize_watchlists_intervals')]),
    ('is_trading_day', 'False', 'initialize_watchlists_intervals'),
    ('hide_window', '登録銘柄'),     # Hide the 'Watchlists' window.
    # Execute the 'initialize_chart_intervals' action in the 'Initialize Chart
    # Intervals' section.
    ('execute_action', 'initialize_chart_intervals'),
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Check the 'Skip Confirmation Screen' checkbox if the current system time
    # is before ${HYPERSBI2:end_time}.
    ('is_trading_day', 'True', [
        ('is_now_before', '${HYPERSBI2:end_time}', [
            ('click', '231, 727'),
            ('click', '278, 838'),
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
        ('is_now_before', '${HYPERSBI2:end_time}', 'start_manual_recording')])]
```

#### Initialize Watchlists Intervals

The following `initialize_watchlists_intervals` action initializes the chart
intervals for the “Watchlists” window.

``` ini
[HYPERSBI2 Actions]
initialize_watchlists_intervals = [
    ('show_window', '登録銘柄'),     # Show the 'Watchlists' window.
    ('click', '1676, 41'),           # Select the 'Tile' view.
    ('press_key', 'tab, 11'),        # Focus on the 'Chart' button.
    ('press_key', 'space'),          # Press the button.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'home'),           # Select the 'Tick' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '600-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '1-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '5-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '10-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '15-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '30-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '1-hour' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '913, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the 'Session' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '763, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the 'Daily' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '863, 89'),            # Select the '100-bars' chart interval.
    ('click', '593, 89'),            # Open the time frame drop-down menu.
    ('press_key', 'home'),           # Select the 'Tick' time frame.
    ('press_key', 'down, 2'),        # Select the '5-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Initialize Chart Intervals

The following `initialize_chart_intervals` action initializes the chart
intervals for the “Chart” window.

``` ini
[HYPERSBI2 Actions]
initialize_chart_intervals = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'home'),           # Select the 'Tick' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '600-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '1-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '3-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '5-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '10-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '15-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '30-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1566, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the '1-hour' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1516, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the 'Session' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1416, 76'),           # Select the '100-bars' chart interval.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'down'),           # Select the 'Daily' time frame.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1665, 76'),           # Open the chart interval drop-down menu.
    ('press_key', 'down, 4'),        # Select the '100-bars' chart interval.
    ('press_key', 'enter'),          # Close the menu.
    ('click', '1121, 76'),           # Open the time frame drop-down menu.
    ('press_key', 'home'),           # Select the 'Tick' time frame.
    ('press_key', 'down, 2'),        # Select the '3-minute' time frame.
    ('press_key', 'enter'),          # Close the menu.
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Replace Watchlist with Hyper SBI 2 Ranking

The following `watch_tick_count` action replaces the stocks in the “Watchlists”
window with new ones recognized in the “Rankings” window.

> **Note**: Hyper SBI updates the “Rankings” window in real time, but the text
> recognition by Tesseract is not as accurate as the scraped market data in the
> “[Create Startup
> Script](https://github.com/carmine560/trading-assistant#create-startup-script)”
> section in the `README.md` file.

``` ini
[HYPERSBI2 Actions]
watch_tick_count = [
    ('show_window', '登録銘柄'),     # Show the 'Watchlists' window.
    ('press_hotkeys', 'ctrl, 7'),    # Open the 'Rankings' window.
    ('sleep', '0.2'),                # Sleep for 0.2 seconds.
    ('click', '38, 39'),             # Select the 'Rankings' tab.
    ('click', '88, 311'),            # Select the 'Tick Count' ranking.
    ('click', '310, 63'),            # Click the 'Prime Market' button.
    ('sleep', '0.4'),                # Sleep for 0.4 seconds.
    # Recognize an alphanumeric column in the region, then copy symbols to the
    # clipboard.
    ('copy_symbols_from_column', '331, 152, 63, 661'),
    ('press_hotkeys', 'alt, f4'),    # Close the window.
    ('sleep', '0.2'),                # Sleep for 0.2 seconds.
    ('click', '41, 115'),            # Select the second watchlist.
    ('click', '1612, 41'),           # Select the 'List' view.
    ('press_key', 'tab, 3'),         # Focus on the stock list pane.
    ('press_hotkeys', 'ctrl, a'),    # Select all stocks.
    ('press_key', 'del'),            # Delete them.
    ('sleep', '0.6'),                # Sleep for 0.6 seconds.
    ('press_hotkeys', 'ctrl, v'),    # Paste the symbols copied above.
    ('press_key', 'enter'),          # Confirm the registration.
    ('sleep', '0.6'),                # Sleep for 0.6 seconds.
    ('click', '1676, 41'),           # Select the 'Tile' view.
    ('press_key', 'tab, 11'),        # Focus on the 'Chart' button.
    ('press_key', 'space'),          # Press the button.
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Replace Watchlist with Market Data on Website

The following `watch_active_stocks` action replaces the stocks in the
“Watchlists” window with new ones scraped from the current market data in the
“[Create Startup
Script](https://github.com/carmine560/trading-assistant#create-startup-script)”
section in the `README.md` file.

> **Note**: The free market data provided by Kabutan has a 20-minute delay.

``` ini
[HYPERSBI2 Actions]
watch_active_stocks = [
    # Copy symbols from the current market data to the clipboard.
    ('copy_symbols_from_market_data',),
    ('show_window', '登録銘柄'),     # Show the 'Watchlists' window.
    ('click', '41, 138'),            # Select the third watchlist.
    ('click', '1612, 41'),           # Select the 'List' view.
    ('press_key', 'tab, 3'),         # Focus on the stock list pane.
    ('press_hotkeys', 'ctrl, a'),    # Select all stocks.
    ('press_key', 'del'),            # Delete them.
    ('sleep', '0.6'),                # Sleep for 0.6 seconds.
    ('press_hotkeys', 'ctrl, v'),    # Paste the symbols copied above.
    ('press_key', 'enter'),          # Confirm the registration.
    ('sleep', '0.6'),                # Sleep for 0.6 seconds.
    ('click', '1676, 41'),           # Select the 'Tile' view.
    ('press_key', 'tab, 11'),        # Focus on the 'Chart' button.
    ('press_key', 'space'),          # Press the button.
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Prepare Order Entry (In Progress)

``` ini
[HYPERSBI2 Actions]
prepare_order_entry = [
    # Get the symbol from the 'Summary' window.
    ('get_symbol',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Recognize the cash balance on the 'Summary' window.
    ('get_cash_balance',),
    # Check if the loss has reached the daily loss limit. If it has, speak the
    # alert text and exit.
    ('check_daily_loss_limit', 'Daily loss limit hit.'),
    # Check if the current number of trades for the day exceeds the maximum
    # daily number of trades. If it does, speak the alert text and exit.
    ('check_maximum_daily_number_of_trades',
     'Maximum daily number of trades exceeded.'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    ('write_share_size',)]           # Enter the calculated share size.
```

#### Prepare to Close Long Position (In Progress)

``` ini
[HYPERSBI2 Actions]
prepare_to_close_long_position = [
    ('click', '315, 727'),           # Select the 'Repayment' tab.
    ('click', '628, 837'),           # Focus on the 'Share Size' text box.
    ('press_hotkeys', 'ctrl, a'),    # Select the existing value.
    ('write_share_size',),           # Enter the calculated share size.
    ('click', '470, 932'),           # Click the 'Market Order' button.
    ('press_key', 'tab, 5'),         # Focus on the 'Sell Order' button.
    ('count_trades', '-10.0'),       # Count the number of trades for the day.
    # Speak the number above and notify you of the readiness of the sell order.
    ('speak_config', 'HYPERSBI2 Variables', 'current_number_of_trades'),
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Open and Close Long Position

The following `open_and_close_long_position` action shows the required windows
and waits for a buy order with the maximum number of shares. If you place the
order, it prepares a sell order for repayment.

``` ini
[HYPERSBI2 Actions]
open_and_close_long_position = [
    # Open Long Position
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '231, 727'),           # Select the 'New Order' tab.
    ('click', '565, 796'),           # Focus on the 'Share Size' text box.
    ('press_hotkeys', 'ctrl, a'),    # Select the existing value.

    # Prepare Order Entry
    # Get the symbol from the 'Summary' window.
    ('get_symbol',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Recognize the cash balance on the 'Summary' window.
    ('get_cash_balance',),
    # Check if the loss has reached the daily loss limit. If it has, speak the
    # alert text and exit.
    ('check_daily_loss_limit', 'Daily loss limit hit.'),
    # Check if the current number of trades for the day exceeds the maximum
    # daily number of trades. If it does, speak the alert text and exit.
    ('check_maximum_daily_number_of_trades',
     'Maximum daily number of trades exceeded.'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    ('write_share_size',),           # Enter the calculated share size.

    ('click', '499, 818'),           # Click the 'Market Order' button.
    ('press_key', 'tab, 3'),         # Focus on the 'Buy Order' button.
    # Speak to confirm that the buy order is ready.
    ('speak_text', 'Long.'),
    # Return the mouse pointer to its previous position.
    ('back_to',),
    ('wait_for_key', 'space'),       # Wait for space input.
    # Wait for the order execution.
    ('wait_for_price', '224, 956, 470, 20, 0'),

    # Prepare to Close Long Position
    ('click', '315, 727'),           # Select the 'Repayment' tab.
    ('click', '628, 837'),           # Focus on the 'Share Size' text box.
    ('press_hotkeys', 'ctrl, a'),    # Select the existing value.
    ('write_share_size',),           # Enter the calculated share size.
    ('click', '470, 932'),           # Click the 'Market Order' button.
    ('press_key', 'tab, 5'),         # Focus on the 'Sell Order' button.
    ('count_trades', '-10.0'),       # Count the number of trades for the day.
    # Speak the number above and notify you of the readiness of the sell order.
    ('speak_config', 'HYPERSBI2 Variables', 'current_number_of_trades'),
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Copy Target Price (In Progress)

``` ini
[HYPERSBI2 Actions]
copy_target_price = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('press_hotkeys', 'ctrl, g'),    # Open the 'Notifications' window.
    ('wait_for_window', '通知設定'), # Wait for the window.
    ('show_window', '通知設定'),     # Show the dialog box.
    ('click', '60, 75'),             # Select the 'Alert List' tab.
    ('click', '885, 170'),           # Click the 'Change' button.
    # Wait for the 'Edit Alert Settings' dialog box.
    ('wait_for_window', 'アラート設定編集'),
    ('show_window', 'アラート設定編集'), # Show the dialog box.
    ('press_key', 'tab, 3'),         # Focus on the 'Target Price' text box.
    ('press_hotkeys', 'ctrl, c'),    # Copy the target price.
    ('press_hotkeys', 'alt, f4'),    # Close the dialog box.
    ('click', '922, 170'),           # Click the 'Delete' button.
    ('press_hotkeys', 'alt, f4'),    # Close the window.
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

#### Place Long Stop Order (In Progress)

``` ini
[HYPERSBI2 Actions]
place_long_stop_order = [
    # Execute the 'copy_target_price' action in the 'Copy Target Price'
    # section.
    ('execute_action', 'copy_target_price'),
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '231, 727'),           # Select the 'New Order' tab.
    ('click', '481, 797'),           # Click the 'To Stop Order' button.
    ('press_key', 'tab'),            # Focus on the 'Stop Price' text box.
    ('press_hotkeys', 'ctrl, v'),    # Paste the target price copied above.
    # Round up the price to a valid tick size using ceiling rounding.
    ('press_key', 'up'),
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.

    # Prepare Order Entry
    # Get the symbol from the 'Summary' window.
    ('get_symbol',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Recognize the cash balance on the 'Summary' window.
    ('get_cash_balance',),
    # Check if the loss has reached the daily loss limit. If it has, speak the
    # alert text and exit.
    ('check_daily_loss_limit', 'Daily loss limit hit.'),
    # Check if the current number of trades for the day exceeds the maximum
    # daily number of trades. If it does, speak the alert text and exit.
    ('check_maximum_daily_number_of_trades',
     'Maximum daily number of trades exceeded.'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    ('write_share_size',),           # Enter the calculated share size.

    ('click', '457, 818'),           # Click the 'Market Order' button.
    ('press_key', 'tab, 3'),         # Focus on the 'Buy Order' button.
    ('press_key', 'space'),          # Place the buy order.
    ('click', '235, 796'),           # Click the 'To Regular Order' button.
    # Speak to confirm the placement of the order.
    ('speak_text', 'Long.'),
    # Return the mouse pointer to its previous position.
    ('back_to',),
    # Wait for the order execution.
    ('wait_for_price', '224, 956, 470, 20, 0'),

    # Prepare to Close Long Position
    ('click', '315, 727'),           # Select the 'Repayment' tab.
    ('click', '628, 837'),           # Focus on the 'Share Size' text box.
    ('press_hotkeys', 'ctrl, a'),    # Select the existing value.
    ('write_share_size',),           # Enter the calculated share size.
    ('click', '470, 932'),           # Click the 'Market Order' button.
    ('press_key', 'tab, 5'),         # Focus on the 'Sell Order' button.
    ('count_trades', '-10.0'),       # Count the number of trades for the day.
    # Speak the number above and notify you of the readiness of the sell order.
    ('speak_config', 'HYPERSBI2 Variables', 'current_number_of_trades'),
    # Return the mouse pointer to its previous position.
    ('back_to',)]
```

### Input Map

The following input map maps mouse buttons and keyboard keys to actions.

``` ini
[HYPERSBI2]
input_map = {
    # The left button is used to click widgets.
    'left': '',
    # Execute the 'show_hide_watchlists' action below. The middle button also
    # toggles between prices and price changes in the order books.
    'middle': 'show_hide_watchlists',
    # The right button is used for context menus.
    'right': '',
    'x1': '',
    'x2': '',
    # Execute the inverse of the action below.
    'f1': 'open_and_close_short_position',
    # Execute the 'open_and_close_long_position' action in the 'Open and Close
    # Long Position' section.
    'f2': 'open_and_close_long_position',
    # Execute the 'update_chart' action below.
    'f3': 'update_chart',
    # The F4 key is used to close a window.
    'f4': '',
    # Execute the 'show_hide_watchlists' action below.
    'f5': 'show_hide_watchlists',
    'f6': '',
    # Execute the 'watch_tick_count' action in the 'Replace Watchlist with
    # Hyper SBI 2 Ranking' section.
    'f7': 'watch_tick_count',
    # Execute the 'watch_active_stocks' action in the 'Replace Watchlist with
    # Market Data on Website' section.
    'f8': 'watch_active_stocks',
    # The F9 key is used for manual recording in the 'Start and Stop Manual
    # Recording' section.
    'f9': '',
    # Execute the 'toggle_indicator' action below.
    'f10': 'toggle_indicator',
    # Execute the 'decrease_chart_time_frame' action below.
    'f11': 'decrease_chart_time_frame',
    # Execute the 'increase_chart_time_frame' action below.
    'f12': 'increase_chart_time_frame'}

[HYPERSBI2 Actions]
show_hide_watchlists = [
    ('show_hide_window', '登録銘柄')] # Show or hide the 'Watchlists' window.
toggle_indicator = [
    ('toggle_indicator',)]           # Toggle the indicator.
update_chart = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '1862, 48'),           # Click the 'Update' button.
    ('click', '1862, 573'),          # Click the 'Update' button.
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Return the mouse pointer to its previous position.
    ('back_to',)]
decrease_chart_time_frame = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('right_click', '1121, 76'),     # Focus on the time frame drop-down menu.
    ('press_key', 'up'),             # Decrease the chart time frame.
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Return the mouse pointer to its previous position.
    ('back_to',)]
increase_chart_time_frame = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('right_click', '1121, 76'),     # Focus on the time frame drop-down menu.
    ('press_key', 'down'),           # Increase the chart time frame.
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    # Return the mouse pointer to its previous position.
    ('back_to',)]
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
    ('speak_cpu_utilization', '1')]

[HYPERSBI2 Schedules]
# Trigger the 'speak_cpu_utilization' action at 08:50:10.
speak_cpu_utilization = ('08:50:10', 'speak_cpu_utilization')
```

#### Speak Number of Seconds until Key Market Times

The following actions and schedules speak the number of seconds until key
market times, including the open, midday break, reopen, and close.

``` ini
[HYPERSBI2 Actions]
speak_seconds_until_open = [
    # Speak seconds until the open.
    ('speak_seconds_until_time', '${Market Data:opening_time}')]
speak_seconds_until_midday_break = [
    # Speak seconds until the midday break.
    ('speak_seconds_until_time', '${Market Data:midday_break_time}')]
speak_seconds_until_reopen = [
    # Speak seconds until the reopen.
    ('speak_seconds_until_time', '${Market Data:reopening_time}')]
speak_seconds_until_close = [
    # Speak seconds until the close.
    ('speak_seconds_until_time', '${Market Data:closing_time}')]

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
# Trigger the 'speak_seconds_until_close' action at 15:24:00.
speak_60_seconds_until_close = ('15:24:00', 'speak_seconds_until_close')
```

## To Do

  * [ ] Modify speak_seconds_until_open
  * [ ] Replace utilization_ratio_entry with Spinbox
  * [ ] Add max_count to show_window()
  * [ ] Move screencast_directory to [trade.process]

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
    # Enter your trading password.
    ('write_string', '${HYPERSBI2:trading_password}'),
    ('press_key', 'tab'),       # Focus on the 'Acknowledgment' checkbox.
    ('press_key', 'space'),     # Check the checkbox.
    ('press_key', 'tab'),       # Focus on the 'Authenticate' button.
    ('press_key', 'enter'),     # Press the button.
    # Wait for and locate the 'OK' button in the region, then click it.
    ('click_widget', 'ok.png', '783, 442, 334, 118'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Execute the 'initialize_watchlists_intervals' action in the 'Initialize
    # Watchlists Intervals' section if the current system time is outside
    # ${HYPERSBI2:start_time}-${HYPERSBI2:end_time}.
    ('is_trading_day', 'True', [
        ('is_now_before', '${HYPERSBI2:start_time}',
         'initialize_watchlists_intervals'),
        ('is_now_after', '${HYPERSBI2:end_time}',
         'initialize_watchlists_intervals')]),
    ('is_trading_day', 'False', 'initialize_watchlists_intervals'),
    ('hide_window', '登録銘柄'), # Hide the 'Watchlists' window.
    ('hide_window', '通知設定'), # Hide the 'Notifications' window.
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
    ('show_window', '登録銘柄'), # Show the 'Watchlists' window.
    ('click', '1676, 41'),       # Select the 'Tile' view.
    ('press_key', 'tab, 11'),    # Focus on the 'Chart' button.
    ('press_key', 'space'),      # Press the button.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'home'),       # Select the 'Tick' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '600-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the '1-minute' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the '5-minute' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the '10-minute' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the '15-minute' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the '30-minute' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the '1-hour' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '913, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the 'Session' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '763, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'down'),       # Select the 'Daily' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('click', '863, 89'),        # Select the '100-bars' chart interval.
    ('click', '593, 89'),        # Open the time frame drop-down menu.
    ('press_key', 'home'),       # Select the 'Tick' time frame.
    ('press_key', 'down, 2'),    # Select the '5-minute' time frame.
    ('press_key', 'enter'),      # Close the menu.
    ('back_to',)]          # Return the mouse pointer to its previous position.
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
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'home'),      # Select the 'Tick' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '600-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '1-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '3-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '5-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '10-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '15-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '30-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1566, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the '1-hour' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1516, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the 'Session' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1416, 76'),      # Select the '100-bars' chart interval.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'down'),      # Select the 'Daily' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1665, 76'),      # Open the chart interval drop-down menu.
    ('press_key', 'down, 4'),   # Select the '100-bars' chart interval.
    ('press_key', 'enter'),     # Close the menu.
    ('click', '1121, 76'),      # Open the time frame drop-down menu.
    ('press_key', 'home'),      # Select the 'Tick' time frame.
    ('press_key', 'down, 2'),   # Select the '3-minute' time frame.
    ('press_key', 'enter'),     # Close the menu.
    ('back_to',)]          # Return the mouse pointer to its previous position.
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
    ('show_window', '登録銘柄'),       # Show the 'Watchlists' window.
    ('press_hotkeys', 'ctrl, 7'),      # Open the 'Rankings' window.
    ('wait_for_window', 'ランキング'), # Wait for the window.
    ('show_window', 'ランキング'),     # Show the window.
    ('click', '38, 39'),               # Select the 'Rankings' tab.
    ('click', '88, 311'),              # Select the 'Tick Count' ranking.
    ('click', '310, 63'),              # Click the 'Prime Market' button.
    ('sleep', '0.4'),                  # Sleep for 0.4 seconds.
    # Recognize an alphanumeric column in the region, then copy symbols to the
    # clipboard.
    ('copy_symbols_from_column', '331, 152, 63, 661'),
    ('press_hotkeys', 'alt, f4'), # Close the window.
    ('sleep', '0.2'),             # Sleep for 0.2 seconds.
    ('click', '41, 115'),         # Select the second watchlist.
    ('click', '1612, 41'),        # Select the 'List' view.
    ('press_key', 'tab, 3'),      # Focus on the stock list pane.
    ('press_hotkeys', 'ctrl, a'), # Select all stocks.
    ('press_key', 'del'),         # Delete them.
    ('sleep', '0.6'),             # Sleep for 0.6 seconds.
    ('press_hotkeys', 'ctrl, v'), # Paste the symbols copied above.
    ('press_key', 'enter'),       # Confirm the registration.
    ('sleep', '0.6'),             # Sleep for 0.6 seconds.
    ('click', '1676, 41'),        # Select the 'Tile' view.
    ('press_key', 'tab, 11'),     # Focus on the 'Chart' button.
    ('press_key', 'space'),       # Press the button.
    ('back_to',)]          # Return the mouse pointer to its previous position.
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
    ('show_window', '登録銘柄'),  # Show the 'Watchlists' window.
    ('click', '41, 138'),         # Select the third watchlist.
    ('click', '1612, 41'),        # Select the 'List' view.
    ('press_key', 'tab, 3'),      # Focus on the stock list pane.
    ('press_hotkeys', 'ctrl, a'), # Select all stocks.
    ('press_key', 'del'),         # Delete them.
    ('sleep', '0.6'),             # Sleep for 0.6 seconds.
    ('press_hotkeys', 'ctrl, v'), # Paste the symbols copied above.
    ('press_key', 'enter'),       # Confirm the registration.
    ('sleep', '0.6'),             # Sleep for 0.6 seconds.
    ('click', '1676, 41'),        # Select the 'Tile' view.
    ('press_key', 'tab, 11'),     # Focus on the 'Chart' button.
    ('press_key', 'space'),       # Press the button.
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Select Margin Trading Type

The following `select_margin_trading_type` sub-action selects the appropriate
margin trading type based on availability.

``` ini
[HYPERSBI2 Actions]
select_margin_trading_type = [
    # Open the margin trading type drop-down menu. The 'Tab' key does not
    # reliably focus on the menu.
    ('click', '254, 750'),
    ('press_key', 'home'),      # Select the 'Cash' option.
    # Select the 'Day Trading on Margin' option or another option if enabled.
    ('press_key', 'down'),
    ('press_key', 'enter')]     # Close the menu.
```

#### Prepare Order Entry

The following `prepare_order_entry` sub-action gathers trading information and
enforces risk controls.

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
     'Maximum daily number of trades exceeded.')]
```

#### Prepare to Close Position

The following `prepare_to_close_position` sub-action prepares and confirms
readiness for a closing market order.

``` ini
[HYPERSBI2 Actions]
prepare_to_close_position = [
    ('click', '636, 859'),   # Click the 'All Shares' button.
    ('click', '470, 932'),   # Click the 'Market Order' button.
    ('press_key', 'tab, 5'), # Focus on the 'Sell Order' or 'Buy Order' button.
    ('count_trades', '-10.0'),  # Count the number of trades for the day.
    # Speak the number above and notify you of the readiness for the closing
    # market order.
    ('speak_config', 'HYPERSBI2 Variables', 'current_number_of_trades'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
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
    ('press_hotkeys', 'ctrl, g'),    # Open the 'Notifications' window.
    ('wait_for_window', '通知設定'), # Wait for the window.
    ('show_window', '通知設定'),     # Show the window.
    ('click', '60, 75'),             # Select the 'Alert List' tab.
    ('click', '885, 170'),           # Click the 'Change' button.
    # Wait for the 'Edit Alert Settings' dialog box.
    ('wait_for_window', 'アラート設定編集', [
        ('hide_window', '通知設定'),
        ('back_to',)]),
    ('show_window', 'アラート設定編集'), # Show the dialog box.
    ('click', '142, 172'),               # Click the 'Target Price' text box.
    ('press_hotkeys', 'ctrl, a'),        # Select the existing value.
    ('press_hotkeys', 'ctrl, c'),        # Copy the target price.
    ('press_hotkeys', 'alt, f4'),        # Close the dialog box.
    ('click', '922, 170'),               # Click the 'Delete' button.
    ('hide_window', '通知設定'),         # Hide the window.
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Place Stop Market Order

The following `place_stop_market_order` sub-action places a stop market order
and switches to the standard order screen.

``` ini
[HYPERSBI2 Actions]
place_stop_market_order = [
    ('click', '456, 818'),   # Click the 'Market Order' button.
    ('press_key', 'tab, 3'), # Focus on the 'Buy Order' or 'Sell Order' button.
    ('press_key', 'space'),  # Place the stop market order.
    ('click', '235, 796')]   # Click the 'To Standard Order' button.
```

#### Cancel All Orders

The following `cancel_all_orders` sub-action cancels all pending orders.

``` ini
[HYPERSBI2 Actions]
cancel_all_orders = [
    ('click', '567, 727'), # Select the 'Cancel' tab.
    ('click', '221, 998'), # Click the 'Cancel All' button.
    ('back_to',)]          # Return the mouse pointer to its previous position.
```

#### Place Long Market Order

The following `place_long_market_order` action prepares and waits for a long
market order with the maximum number of shares. If you place the order, it
prepares a sell market order for repayment.

``` ini
[HYPERSBI2 Actions]
place_long_market_order = [
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '231, 727'),      # Select the 'New Order' tab.
    # Execute the 'select_margin_trading_type' action in the 'Select Margin
    # Trading Type' section.
    ('execute_action', 'select_margin_trading_type'),
    ('click', '499, 818'),           # Click the 'Market Order' button.
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.
    # Execute the 'prepare_order_entry' action in the 'Prepare Order Entry'
    # section.
    ('execute_action', 'prepare_order_entry'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    ('write_share_size',),            # Enter the calculated share size.
    ('press_key', 'tab, 4'),          # Focus on the 'Buy Order' button.
    # Speak to confirm that the long market order is ready.
    ('speak_text', 'Long market order.'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Wait for a 'Space' key press. If the 'Esc' key is pressed, remove the
    # focus from the button.
    ('wait_for_key', 'space', [
        ('press_hotkeys', 'shift, tab')]),
    ('wait_for_price', '224, 952, 235, 20, 0'), # Wait for the order execution.

    ('click', '315, 727'),      # Select the 'Repayment' tab.
    # Execute the 'prepare_to_close_position' action in the 'Prepare to Close
    # Position' section.
    ('execute_action', 'prepare_to_close_position')]
```

#### Place Long Limit Order

The following `place_long_limit_order` action prepares and waits for a long
limit order with the maximum number of shares. If you place the order, it
prepares a sell market order for repayment.

``` ini
[HYPERSBI2 Actions]
place_long_limit_order = [
    # Execute the 'copy_target_price' action in the 'Copy Target Price'
    # section.
    ('execute_action', 'copy_target_price'),
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '231, 727'),      # Select the 'New Order' tab.
    # Execute the 'select_margin_trading_type' action in the 'Select Margin
    # Trading Type' section.
    ('execute_action', 'select_margin_trading_type'),
    ('click', '465, 818'),           # Click the 'Limit Order' button.
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.
    # Execute the 'prepare_order_entry' action in the 'Prepare Order Entry'
    # section.
    ('execute_action', 'prepare_order_entry'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    ('write_share_size',),            # Enter the calculated share size.
    ('press_key', 'tab, 2'),          # Focus on the 'Limit Price' text box.
    ('press_hotkeys', 'ctrl, v'),     # Paste the target price copied above.
    # Round down the price to a valid tick size using floor rounding.
    ('press_key', 'down'),
    ('press_key', 'tab, 4'),          # Focus on the 'Buy Order' button.
    ('press_key', 'space'),           # Place the stop market order.
    # Speak to confirm that the long market order is ready.
    ('speak_text', 'Long limit order.'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Wait for the order execution. If the 'Esc' key is pressed, cancel all
    # pending orders.
    ('wait_for_price', '224, 952, 235, 20, 0', 'cancel_all_orders'),

    ('click', '315, 727'),      # Select the 'Repayment' tab.
    # Execute the 'prepare_to_close_position' action in the 'Prepare to Close
    # Position' section.
    ('execute_action', 'prepare_to_close_position')]
```

#### Place Long Stop Market Order

The following `place_long_stop_market_order` action prepares and places a long
stop market order, using the target price copied from an existing alert, with
the maximum number of shares. If the position is executed, it prepares a sell
market order for repayment.

``` ini
[HYPERSBI2 Actions]
place_long_stop_market_order = [
    # Execute the 'copy_target_price' action in the 'Copy Target Price'
    # section.
    ('execute_action', 'copy_target_price'),
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '231, 727'),      # Select the 'New Order' tab.
    # Execute the 'select_margin_trading_type' action in the 'Select Margin
    # Trading Type' section.
    ('execute_action', 'select_margin_trading_type'),
    ('click', '481, 797'),        # Click the 'To Stop Order' button.
    ('press_key', 'tab'),         # Focus on the 'Stop Price' text box.
    ('press_hotkeys', 'ctrl, v'), # Paste the target price copied above.
    # Round up the price to a valid tick size using ceiling rounding.
    ('press_key', 'up'),
    ('press_hotkeys', 'shift, tab'), # Focus on the 'Share Size' text box.
    # Execute the 'prepare_order_entry' action in the 'Prepare Order Entry'
    # section.
    ('execute_action', 'prepare_order_entry'),
    ('calculate_share_size', 'long'), # Calculate the share size.
    ('write_share_size',),            # Enter the calculated share size.
    # Execute the 'place_stop_market_order' action in the 'Place Stop Market
    # Order' section.
    ('execute_action', 'place_stop_market_order'),
    # Speak to confirm the placement of the long stop market order.
    ('speak_text', 'Long stop market order.'),
    ('back_to',),          # Return the mouse pointer to its previous position.
    # Wait for the order execution. If the 'Esc' key is pressed, cancel all
    # pending orders.
    ('wait_for_price', '224, 952, 235, 20, 0', 'cancel_all_orders'),

    ('click', '315, 727'),      # Select the 'Repayment' tab.
    # Execute the 'prepare_to_close_position' action in the 'Prepare to Close
    # Position' section.
    ('execute_action', 'prepare_to_close_position')]
```

### Input Map

The following input map maps mouse buttons and keyboard keys to actions.

> **Note**: I assigned the `place_long_limit_order` action in the “[Place Long
> Limit Order](#place-long-limit-order)” and the `place_long_stop_market_order`
> action in the “[Place Long Stop Market Order](#place-long-stop-market-order)”
> section—and their inverses—to the right-side function keys because I use my
> left hand to set an alert with the mouse.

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
    'f3': 'update_chart',       # Execute the 'update_chart' action below.
    'f4': 'toggle_indicator',   # Execute the 'toggle_indicator' action below.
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
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('click', '1862, 48'),      # Click the 'Update' button.
    ('click', '1862, 573'),     # Click the 'Update' button.
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
toggle_indicator = [
    ('toggle_indicator',)]      # Toggle the indicator.
show_hide_watchlists = [
    ('show_hide_window', '登録銘柄')] # Show or hide the 'Watchlists' window.
decrease_chart_time_frame = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('right_click', '1121, 76'), # Focus on the time frame drop-down menu.
    ('press_key', 'up'),         # Decrease the chart time frame.
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('back_to',)]          # Return the mouse pointer to its previous position.
increase_chart_time_frame = [
    # Show the 'Chart' window.
    ('show_window',
     '個別チャート\\s.*\\((${Market Data:securities_code_regex})\\)'),
    ('right_click', '1121, 76'), # Focus on the time frame drop-down menu.
    ('press_key', 'down'),       # Increase the chart time frame.
    # Show the 'Summary' window.
    ('show_window',
     '個別銘柄\\s.*\\((${Market Data:securities_code_regex})\\)'),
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

#### Speak Number of Seconds until Key Market Times

The following actions and schedules speak the number of seconds until key
market times, including the open, midday break, reopen, and close.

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
speak_seconds_until_close = [
    # Speak seconds until the close.
    ('is_trading_day', 'True', [
        ('speak_seconds_until_time', '${Market Data:closing_time}')])]
speak_seconds_until_end = [
    # Speak seconds until ${HYPERSBI2:end_time}.
    ('speak_seconds_until_time', '${HYPERSBI2:end_time}')]

[HYPERSBI2 Schedules]
# Trigger the 'speak_seconds_until_open' action at 08:59:00.
speak_60_seconds_until_open = ('08:59:00', 'speak_seconds_until_open')
# Trigger the 'speak_seconds_until_open' action at 08:59:30.
speak_30_seconds_until_open = ('08:59:30', 'speak_seconds_until_open')
# Trigger the 'speak_seconds_until_end' action at 09:59:00.
speak_60_seconds_until_end = ('09:59:00', 'speak_seconds_until_end')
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

## Demonstration Video

The following YouTube video demonstrates:

  * the `login` action in the “[Login](#login)” section,
  * the `watch_tick_count` action in the “[Replace Watchlist with Hyper SBI 2
    Ranking](#replace-watchlist-with-hyper-sbi-2-ranking)” section,
  * and the `place_long_market_order` action in the “[Place Long Market
    Order](#place-long-market-order)” section.

[![Python-assisted Discretionary Day Trading on Margin using Hyper SBI 2
3.3.0](https://img.youtube.com/vi/e7vmm5BtsKc/0.jpg)](https://www.youtube.com/watch?v=e7vmm5BtsKc)

## To Do

  * [x] Modify speak_seconds_until_open
  * [ ] Replace utilization_ratio_entry with Spinbox
  * [ ] Add max_count to show_window()
  * [x] Move screencast_directory and screencast_regex to [trade.process]
  * [x] Fix recursively_execute_action()
  * [x] Fix execute_action
  * [x] Add trading_password and authentication_code

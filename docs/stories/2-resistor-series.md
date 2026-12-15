# Resistor series

Status: done (2026-07-06)

In addition to providing available resistor values, there should be an option to pick standard series like E3, E6, E12, E24.

* around available resistor values, there should be tabs: E3, E6, E12, E24, Custom
* predefined resistor value series (E3-E24) should be hardcoded (not editable) and list appropriate values (for E3 there will be: 1, 2.2, 4.7, 10, 22, 47, 100 etc., up to 100 MOhm). It means that selecting a given tab should put appropriate values into the text area.
* predefined values in textarea should use suffix tokens and be grouped by decade rows for all predefined tabs (one decade row per line, e.g. base values, then x10, then x100, etc.). Example for E3:
** line 1 (no suffix): 1, 2.2, 4.7
** line 2 (no suffix): 10, 22, 47
** line 3 (`k` suffix): 1k, 2.2k, 4.7k
* textarea for tabs with predefined value series should be in read-only mode
* custom tab should allow providing resistor values by hand:
** comma or newline separated values
** `k` and `M` suffixes supported (`k` means kilo, 1000; `M` means mega, 1000000). Suffixes are case-insensitive. There can be a space between value and suffix or not. '4.7k' means 4700, '1 k' means 1000.
** custom values should be stored in memory so that when moving away from it and getting back, the user should see previous values. Refreshing the page should wipe them out.
** invalid values should produce a validation error explaining which value is incorrect
** presence of any invalid token should block calculation
* 'Calculate' button works on values from active tab only
* first tab is active by default

Decade values
* min value: 1 Ohm
* max value: 100 MOhm
* for predefined tabs (E3, E6, E12, E24), values are generated as: base_value * 10^n, where n is 0..8, and only values within [1, 100000000] are included
* generated values should be sorted ascending and deduplicated
* base decade values per tab:
** E3: 1.0, 2.2, 4.7
** E6: 1.0, 1.5, 2.2, 3.3, 4.7, 6.8
** E12: 1.0, 1.2, 1.5, 1.8, 2.2, 2.7, 3.3, 3.9, 4.7, 5.6, 6.8, 8.2
** E24: 1.0, 1.1, 1.2, 1.3, 1.5, 1.6, 1.8, 2.0, 2.2, 2.4, 2.7, 3.0, 3.3, 3.6, 3.9, 4.3, 4.7, 5.1, 5.6, 6.2, 6.8, 7.5, 8.2, 9.1
* decade examples:
** E3: 1, 2.2, 4.7, 10, 22, 47, 100, 220, 470, ... , 10M, 22M, 47M, 100M
** E6: 1, 1.5, 2.2, 3.3, 4.7, 6.8, 10, 15, 22, 33, 47, 68, ... , 68M
** E12: 1, 1.2, 1.5, 1.8, 2.2, 2.7, 3.3, 3.9, 4.7, 5.6, 6.8, 8.2, ... , 82M
** E24: 1, 1.1, 1.2, 1.3, 1.5, 1.6, 1.8, 2.0, 2.2, 2.4, 2.7, 3.0, 3.3, ... , 91M

QA notes
* create unit tests for suffixes
* create e2e tests for each tab; run up to three calculations per tab and assert results
* for custom tab, use values with different separators and with and without suffixes


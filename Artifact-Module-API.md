This page documents the official API functions available to artifact module developers in iLEAPP. Use these functions for file access, data parsing, error handling, and common conversions to ensure robust and consistent module behavior.

# Table of Contents
- [File and Path Utilities](#file-and-path-utilities)
- [Text and Plist File Reading](#text-and-plist-file-reading)
- [SQLite Database Utilities](#sqlite-database-utilities)
- [Timestamp and Date Conversion](#timestamp-and-date-conversion)
- [Data Formatting and Conversion](#data-formatting-and-conversion)
- [Miscellaneous Utilities](#miscellaneous-utilities)

# File and Path Utilities
#### sanitize_file_path(filename, replacement_char='')
> Removes illegal characters from file paths (for Windows compatibility).
#### sanitize_file_name(filename, replacement_char='')
> Removes illegal characters from file names (for Windows compatibility).
#### get_next_unused_name(path)
> Returns a new file path if the given one already exists, appending -01, -02, etc.
#### get_file_path(files_found, filename, skip=False)
> Finds and returns a file path from a list of found files, optionally skipping files containing a substring.

# Text and Plist File Reading
#### get_txt_file_content(file_path)
> Reads a text file and returns its content as a list of lines. Handles errors gracefully.
#### get_plist_content(data)
> Loads and parses a plist from bytes. Handles both standard and NSKeyedArchiver plists.
#### get_plist_file_content(file_path)
> Loads and parses a plist from a file. Handles both standard and NSKeyedArchiver plists.

# SQLite Database Utilities
#### get_sqlite_db_path(path)
> Returns a platform-correct SQLite DB path (handles Windows long paths).
#### open_sqlite_db_readonly(path)
> Opens a SQLite DB in read-only mode, preserving original files.
#### attach_sqlite_db_readonly(path, db_name)
> Returns an ATTACH statement for a SQLite DB in read-only mode.
#### get_sqlite_db_records(path, query, attach_query=None)
> Executes a query and returns records from a SQLite DB.
#### get_sqlite_multiple_db_records(path_list, query, data_headers)
> Executes a query across multiple SQLite DBs and aggregates results.
#### does_column_exist_in_db(path, table_name, col_name)
> Checks if a column exists in a SQLite table.
#### does_table_exist_in_db(path, table_name)
> Checks if a table exists in a SQLite DB.
#### does_view_exist_in_db(path, table_name)
> Checks if a view exists in a SQLite DB.

# Timestamp and Date Conversion
#### convert_unix_ts_in_seconds(ts)
> Normalizes Unix timestamps to seconds.
#### convert_unix_ts_to_utc(ts)
> Converts a Unix timestamp to UTC datetime.
#### convert_unix_ts_to_str(ts)
> Converts a Unix timestamp to a formatted string.
#### convert_human_ts_to_utc(ts)
> Converts a human-readable timestamp to UTC datetime.
#### convert_cocoa_core_data_ts_to_utc(cocoa_core_data_ts)
> Converts Cocoa Core Data timestamps to UTC.
#### convert_log_ts_to_utc(str_dt)
> Converts log-formatted timestamps to UTC.
#### convert_local_to_utc(local_timestamp_str)
> Converts a local timestamp string with offset to UTC.
#### convert_time_obj_to_utc(ts)
> Sets a datetime object to UTC.
#### convert_utc_human_to_timezone(utc_time, time_offset)
> Converts a UTC datetime to a specified timezone.
#### convert_ts_int_to_timezone(time, time_offset)
> Converts an integer timestamp to a specified timezone.
#### webkit_timestampsconv(webkittime)
> Converts WebKit timestamps to UTC.
#### convert_ts_human_to_utc(ts)
> Converts a human-readable timestamp to UTC.
#### convert_ts_int_to_utc(ts)
> Converts an integer timestamp to UTC.
#### convert_unix_ts_to_timezone(ts, timezone_offset)
> Converts a Unix timestamp to a specified timezone.
#### convert_ts_human_to_timezone_offset(ts, timezone_offset)
> Converts a human-readable timestamp to a specified timezone.
#### convert_plist_date_to_timezone_offset(plist_date, timezone_offset)
> Converts a plist date to a specified timezone.
#### convert_plist_date_to_utc(plist_date)
> Converts a plist date to UTC.
#### get_birthdate(date)
> Converts a Cocoa epoch date to a human-readable string.

# Data Formatting and Conversion
#### convert_bytes_to_unit(size)
> Converts a byte size to a human-readable string (e.g., KB, MB).
#### strings_raw(data)
> Returns a string of printable characters from bytes, replacing non-printables with ..
#### strings(data)
> Returns printable strings from bytes, similar to the Linux strings command.
#### generate_hexdump(data, char_per_row = 5)
> Returns an HTML table of a hexdump of the data.

# Miscellaneous Utilities
#### logfunc(message="")
> Log messages to the HTML report and optionally to the GUI.
#### generate_thumbnail(imDirectory, imFilename, seeker, report_folder)
> Generates or finds a thumbnail for an image and returns an HTML tag.
#### get_resolution_for_model_id(model_id: str)
> Returns screen resolution info for a given iOS model ID.

# Usage Notes
- Always use these API functions for file access, data parsing, and conversions in your artifact modules.
- This ensures consistent error handling and future compatibility as the iLEAPP core evolves.
- If you need a utility not listed here, consider submitting a feature request or PR to extend the API.
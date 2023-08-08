Entity Framework Core allows providers to translate query expressions to SQL for database evaluation. For example, MySQL supports [regular expression operations](https://dev.mysql.com/doc/refman/8.0/en/regexp.html), and the MySQL EF Core provider automatically translates .NET's [`Regex.IsMatch`](https://docs.microsoft.com/dotnet/api/system.text.regularexpressions.regex.ismatch) to use this feature. Since evaluation happens at the server, table data doesn't need to be transferred to the client (saving bandwidth), and in some cases indexes can be used to speed things up. The same C# code on other providers will trigger client evaluation.

# Date and time functions

.NET                           | SQL
------------------------------ | ---
DateTime.Now                   | [CURRENT_TIMESTAMP()](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_current-timestamp)
DateTime.Today                 | [CURDATE()](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_curdate)
DateTime.UtcNow                | [UTC_TIMESTAMP()](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_utc-timestamp)
DateTime.AddDays(value)        | [DATE_ADD(date,INTERVAL expr DAY)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_date-add)
DateTime.AddHours(value)       | [DATE_ADD(date,INTERVAL expr HOUR)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_date-add)
DateTime.AddMinutes(value)     | [DATE_ADD(date,INTERVAL expr MINUTE)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_date-add)
DateTime.AddMonths(value)      | [DATE_ADD(date,INTERVAL expr MONTH)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_date-add)
DateTime.AddSeconds(value)     | [DATE_ADD(date,INTERVAL expr SECOND)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_date-add)
DateTime.AddYears(value)       | [DATE_ADD(date,INTERVAL expr YEAR)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_date-add)
DateTime.Date                  | [CONVERT(expr,DATE))](https://dev.mysql.com/doc/refman/8.0/en/cast-functions.html#function_convert)
DateTime.Day                   | [EXTRACT(DAY FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
DateTime.DayOfYear             | [DAYOFYEAR(date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_dayofyear)
DateTime.TimeOfDay             | [CAST(expr AS TIME)](https://dev.mysql.com/doc/refman/8.0/en/cast-functions.html#function_cast)
DateTime.Hour                  | [EXTRACT(HOUR FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
DateTime.Minute                | [EXTRACT(MINUTE FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
DateTime.Month                 | [EXTRACT(MONTH FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
DateTime.Second                | [EXTRACT(SECOND FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
DateTime.Milliseconds          | [EXTRACT(MICROSECOND FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
DateTime.Year                  | [EXTRACT(YEAR FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
TimeSpan.Hours                 | [EXTRACT(HOUR FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
TimeSpan.Minutes               | [EXTRACT(MINUTE FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
TimeSpan.Seconds               | [EXTRACT(SECOND FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)
TimeSpan.Milliseconds          | [EXTRACT(MICROSECOND FROM date)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_extract)

# DateDiff functions

.NET                                                  | SQL
------------------------------------------------------| ---
EF.Functions.DateDiffYear(startDate, endDate)         | [TIMESTAMPDIFF(YEAR,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)
EF.Functions.DateDiffMonth(startDate, endDate)        | [TIMESTAMPDIFF(MONTH,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)
EF.Functions.DateDiffDay(startDate, endDate)          | [TIMESTAMPDIFF(DAY,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)
EF.Functions.DateDiffHour(startDate, endDate)         | [TIMESTAMPDIFF(HOUR,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)
EF.Functions.DateDiffMinute(startDate, endDate)       | [TIMESTAMPDIFF(MINUTE,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)
EF.Functions.DateDiffSecond(startDate, endDate)       | [TIMESTAMPDIFF(SECOND,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)
EF.Functions.DateDiffMicrosecond(startDate, endDate)  | [TIMESTAMPDIFF(MICROSECOND,datetime_expr1,datetime_expr2)](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_timestampdiff)

# Numeric functions

.NET                    | SQL
----------------------- | --------------------
EF.Functions.Degrees(radians) | [DEGREES(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_degrees)
EF.Functions.Radians(degrees) | [RADIANS(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_radians)
Math.Abs(value)         | [ABS(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_abs)
Math.Acos(d)            | [ACOS(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_acos)
Math.Asin(d)            | [ASIN(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_asin)
Math.Atan(d)            | [ATAN(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_atan)
Math.Atan2(y, x)        | [ATAN2(Y,X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_atan2)
Math.Ceiling(d)         | [CEILING(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_ceiling)
Math.Cos(d)             | [COS(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_cos)
Math.Exp(d)             | [EXP(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_exp)
Math.Floor(d)           | [FLOOR(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_floor)
Math.Log(d)             | [LOG(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_log)
Math.Log10(d)           | [LOG10(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_log10)
Math.Max(x, y)          | [GREATEST(value1,value2,...)](https://dev.mysql.com/doc/refman/8.0/en/comparison-operators.html#function_greatest)
Math.Min(x, y)          | [LEAST(value1,value2,...)](https://dev.mysql.com/doc/refman/8.0/en/comparison-operators.html#function_least)
Math.Pow(x, y)          | [POW(X,Y)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_pow)
Math.Round(d)           | [ROUND(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_round)
Math.Round(d, decimals) | [ROUND(X,D)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_round)
Math.Sin(a)             | [SIN(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_sin)
Math.Sign(value)        | [SIGN(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_sign)
Math.Sqrt(d)            | [SQRT(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_sqrt)
Math.Tan(a)             | [TAN(X)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_tan)
Math.Truncate(d)        | [TRUNCATE(X,D)](https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html#function_truncate)

# String functions

.NET                                                          | SQL
------------------------------------------------------------- | ---
EF.Functions.Like(matchExpression, pattern)                   | [expr LIKE pat [ESCAPE 'escape_char']](https://dev.mysql.com/doc/refman/8.0/en/string-comparison-functions.html#operator_like)
EF.Functions.Like(matchExpression, pattern, escapeCharacter)  | [expr LIKE pat [ESCAPE 'escape_char']](https://dev.mysql.com/doc/refman/8.0/en/string-comparison-functions.html#operator_like)
string.IsNullOrWhiteSpace(value)                              | [ISNULL(expr)](https://dev.mysql.com/doc/refman/8.0/en/comparison-operators.html#function_isnull), [TRIM([remstr FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
string.Concat(value1, value2, ...)                            | [CONCAT(str1,str2,...)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_concat)
stringValue.Contains(value)                                   | [expr LIKE pat [ESCAPE 'escape_char']](https://dev.mysql.com/doc/refman/8.0/en/string-comparison-functions.html#operator_like), [LOCATE(substr,str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_locate)
stringValue.EndsWith(value)                                   | [expr LIKE pat [ESCAPE 'escape_char']](https://dev.mysql.com/doc/refman/8.0/en/string-comparison-functions.html#operator_like), [RIGHT(str,len)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_right)
stringValue.FirstOrDefault()                                  | [SUBSTRING(str,pos,len)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_substring)
stringValue.IndexOf(value)                                    | [LOCATE(substr,str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_locate)
stringValue.IndexOf(value, startIndex)                                    | [LOCATE(substr,str,pos)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_locate)
stringValue.LastOrDefault()                                   | [SUBSTRING(str,pos,len)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_substring), [CHAR_LENGTH(str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_char-length)
stringValue.Length                                            | [CHAR_LENGTH(str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_char-length)
stringValue.PadLeft(length)                                   | [LPAD(str,len,padstr)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_lpad)
stringValue.PadLeft(length, char)                             | [LPAD(str,len,padstr)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_lpad)
stringValue.PadRight(length)                                  | [RPAD(str,len,padstr)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_rpad)
stringValue.PadRight(length, char)                            | [RPAD(str,len,padstr)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_rpad)
stringValue.Replace(oldValue, newValue)                       | [REPLACE(str,from_str,to_str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_replace)
stringValue.StartsWith(value)                                 | [expr LIKE pat [ESCAPE 'escape_char']](https://dev.mysql.com/doc/refman/8.0/en/string-comparison-functions.html#operator_like), [LEFT(str,len)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_left)
stringValue.Substring(startIndex, length)                     | [SUBSTRING(str,pos,len)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_substring)
stringValue.ToLower()                                         | [LOWER(str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_lower)
stringValue.ToUpper()                                         | [UPPER(str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_upper)
stringValue.Trim()                                            | [TRIM([remstr FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
stringValue.Trim(trimChar)                                    | [TRIM([remstr FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
stringValue.TrimEnd()                                         | [TRIM([{BOTH \| LEADING \| TRAILING} [remstr] FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
stringValue.TrimEnd(trimChar)                                 | [TRIM([{BOTH \| LEADING \| TRAILING} [remstr] FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
stringValue.TrimStart()                                       | [TRIM([{BOTH \| LEADING \| TRAILING} [remstr] FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
stringValue.TrimStart(trimChar)                               | [TRIM([{BOTH \| LEADING \| TRAILING} [remstr] FROM] str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_trim)
Regex.IsMatch(stringValue, "^A+")                             | [expr REGEXP pat](https://dev.mysql.com/doc/refman/8.0/en/regexp.html#operator_regexp)

# Blob functions
.NET                                     | SQL
---------------------------------------- | --------------------
bytesArray.ElementAt(index)              | [ASCII(SUBSTRING(str, start, extract))](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_substring)

# Miscellaneous functions

.NET                                     | SQL
---------------------------------------- | --------------------
Guid.NewGuid()                           | [UUID()](https://dev.mysql.com/doc/refman/8.0/en/miscellaneous-functions.html#function_uuid)
EF.Functions.Hex(value)                  | [HEX(str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_hex)
EF.Functions.Unhex(value)                | [UNHEX(str)](https://dev.mysql.com/doc/refman/8.0/en/string-functions.html#function_unhex)

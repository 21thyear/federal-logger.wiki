# upload_new_logs
arguments: id, string[]

Use example:
`mycursor.execute(\
f"INSERT INTO logs_discord (date, text) VALUES ('{now.strftime('%d/%m/%Y, %H:%M:%S')}', '{str}')")`
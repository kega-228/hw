## Zadacha 1
1. 94
2. 443
3. системні служби(135, 5040, 49666, 49667, 49668), Мережеві порти ядра(445, 139), програми на комп'ютері та ін.
4.ESTABLISHED - активний двосторонній обмін даними, TIME_WAIT - очікування остаточного очищення сокета в пам'яті, CLOSE_WAIT - Очікування закриття з'єднання з боку програми, LISTENING - очікування вхідних запитів
5.Google, microsoft, steam, telegram, discord, viber, razer

## Zadacha 2
| Порт     | Протокол | Сервіс     | Опис                                  |
| -------- | -------- | ---------- | ------------------------------------- |
| 20, 21   | TCP      | FTP        | File Transfer Protocol                |
| 22       | TCP      | SSH        | Secure Shell                          |
| 23       | TCP      | Telnet     | Telnet                                |
| 25       | TCP      | SMTP       | Simple Mail Transfer Protocol         |
| 53       | TCP/UDP  | DNS        | Domain Name System                    |
| 67, 68   | UDP      | DHCP       | Dynamic Host Configuration Protocol   |
| 80       | TCP      | HTTP       | Hypertext Transfer Protocol           |
| 110      | TCP      | POP3       | Post Office Protocol v3               |
| 123      | UDP      | NTP        | Network Time Protocol                 |
| 135      | TCP      | RPC        | Remote Procedure Call                 |
| 139      | TCP      | NetBIOS    | NetBIOS Session Service               |
| 143      | TCP      | IMAP       | Internet Message Access Protocol      |
| 161, 162 | UDP      | SNMP       | Simple Network Management Protocol    |
| 389      | TCP/UDP  | LDAP       | Lightweight Directory Access Protocol |
| 443      | TCP      | HTTPS      | HTTP Secure                           |
| 445      | TCP      | SMB        | Server Message Block                  |
| 1433     | TCP      | MSSQL      | Microsoft SQL Server                  |
| 3306     | TCP      | MySQL      | MySQL / MariaDB                       |
| 3389     | TCP/UDP  | RDP        | Remote Desktop Protocol               |
| 5432     | TCP      | PostgreSQL | Remote Desktop Protocol               |

## Zadacha 3
1. 0-1023 - Well-known ports, 1024-49151 - зареєстровані порти, 49152-65535 - Динамічні порти
2. Бо інші заняті були
3. Незакріплені порти, які може використовувати кожен
4. не

5. відправляється на сервер число, від відправляєє обратно число+1 та інше число, а клієнт приймає ці числа і друге також відправляє до сервера
6. сервер у режимі LISTENING отримує цифру від клієнта і відбувається 3-way handshake
7. сервер відправить RST до клієнта і він зрозуміє, що підключитись не вийде
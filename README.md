# Event Manager

A PHP and MySQL web app for creating events and following them. People can browse and sort events, comment on them and edit their profile. Admins can mark top events, see who is attending and moderate events.

![Events list](https://i.ibb.co/2ZcGT4z/chrome-UTs-Mj-DTedv.png)

## Setup

You need [XAMPP](https://www.apachefriends.org) with Apache and MySQL.

1. Clone the repository into the `htdocs` folder of your XAMPP installation:
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/alexmihalascu/event_manager.git
   ```
2. Start Apache and MySQL from the XAMPP control panel.
3. In [phpMyAdmin](http://localhost/phpmyadmin), create a database and import `sqlfile/event_manager.sql` or `sqlfile/eventdbv3.sql`.
4. Open [http://localhost/event_manager](http://localhost/event_manager).

## More screenshots

### Event details with comments
![Event details with comments](https://i.ibb.co/StjpwWy/chrome-T3-HATIr-Lr6.png)

### Admin controls
![Admin controls on an event](https://i.ibb.co/b6KwsGh/chrome-wdpek-XCS6j.png)

### Profile editing
![Profile editing](https://i.ibb.co/7yYkqvj/chrome-52b5lt-C3f-V.png)

### Welcome screen
![Welcome screen](https://i.ibb.co/HDd1Lm7/chrome-orf-ZMASDoj.png)

## License

[MIT](LICENSE)

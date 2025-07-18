Great! You installed the bot... now what?

---

## First Run

- You will be prompted to enter your "Bot Token" - you must enter this! This is mentioned in Installation.
- All Settings files will automatically be copied into the `/user/settings/` directory on first run.  You are welcome to manually copy those settings files if you want to get a head start on customization.
- You should get an outdated greeting message with a fraction of the bot's actual features!

---

## Settings Management

**It is strongly recommended to install [Visual Studio Code](https://code.visualstudio.com/)** as this is very good text editor for adjusting the Bot settings (Sorry no fancy Gradio interface!)

You do not have to worry about Updates ruining/discarding your settings - the `/user/` directory is ignored by git.

If new main settings are added to `config.yaml`, you will see a message on script init to alert you of the missing settings, which you can then migrate from `/settings_templates`

---

## Discord Settings

Not to be confused with internal bot settings - there are many options at your fingertips on the Discord side.

Take some time to explore Permissions in your server that are associated with the bot.
- Adjust which channels the bot may join
- Limit commands to certain roles/etc

---

## Text Generation WebUI

**Applicable if you installed the bot with TGWUI Integration**
# Friday-
import datetime
import os
import platform
import webbrowser


def greet_user():
    hour = datetime.datetime.now().hour
    if hour < 12:
        time_of_day = "Good morning"
    elif hour < 18:
        time_of_day = "Good afternoon"
    else:
        time_of_day = "Good evening"

    print(f"Friday: {time_of_day}, sir. Ready and online.")


def handle_command(command: str) -> bool:
    cmd = command.strip().lower()

    if cmd in ("exit", "quit", "bye"):
        print("Friday: Shutting down for now. Have a good one, sir.")
        return False

    if cmd in ("time", "what time is it"):
        now = datetime.datetime.now().strftime("%I:%M %p")
        print(f"Friday: It is {now}, sir.")
        return True

    if cmd in ("date", "today", "what is the date"):
        today = datetime.datetime.now().strftime("%A, %B %d, %Y")
        print(f"Friday: Today is {today}, sir.")
        return True

    if cmd in ("system", "system info", "status"):
        print(
            f"Friday: Running on {platform.system()} {platform.release()} "
            f"({platform.machine()})."
        )
        return True

    if cmd.startswith("open "):
        target = command[5:].strip()
        if not target:
            print("Friday: Please tell me what website or URL to open, sir.")
            return True
        url = target if target.startswith(("http://", "https://")) else f"https://{target}"
        print(f"Friday: Opening {url}...")
        webbrowser.open(url)
        return True

    if cmd == "help":
        print("Friday: Available commands -> time, date, system, open <website>, exit")
        return True

    print(f"Friday: Noted your command '{command.strip()}'. (Type 'help' for options)")
    return True


def main():
    greet_user()
    while True:
        try:
            user_input = input("\nYou: ")
            if not handle_command(user_input):
                break
        except KeyboardInterrupt:
            print("\nFriday: Session interrupted. Standing by, sir.")
            break


if __name__ == "__main__":
    main()

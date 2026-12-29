# Family Christmas List

Kids and grandkids add wishes. Parents claim items and mark them bought. Purchase status stays hidden from the kids.

Open the site: https://brandnu76.github.io/family-christmas-list/

Wishes sync through the private data repo (`family-christmas-list-data`), not this public site. Bought, claimed, price, and parent notes stay encrypted with the parent passcode.

## Parents' lists and photos

Parents have wish lists on the home screen and in **See everyone's wishes**. They are left out of the Shopping tabs, because both parents share those.

A wish can have a photo or screenshot. The app shrinks it, removes its location data, and saves it in `photos/` in the private data repo. A removed wish keeps its photo until a parent deletes it for good. Even then it stays in the repo's Git history. Starting a new year keeps the photos so the saved copy still works.

## Removed wishes and past years

A removed wish moves to **Recently removed** (the latest 40) until the next new year. Parents → Settings → **See past years** shows the copies in `archive/`.

## Kids' gift plan

On a parent's list, kids can tap **I'm getting this** so two of them don't buy the same gift. The plan is `kids-plan.json` in the private data repo, encrypted with a code only the kids share. The parent passcode does not open it. If the code is forgotten, starting over erases the plan.

## Names and budgets

Parents → Settings → **Family and budgets** changes names, budgets, and whose list a grandkid is under. The total is the sum of the budgets.

## Wishes from a link

Paste a link and the name is optional. The app reads a first guess from the address. A GitHub Actions workflow in the private data repo then opens the page and fills in the name, price, and picture, usually within a minute or two. Many big shops block this, so **Edit** on a wish lets anyone fix it.

## Starting a new year

Parents → Settings → **Start a new year** saves the list to `archive/<year>.json` in the private data repo, then clears wishes, claims, prices, and notes. Names, budgets, and the passcode stay. To undo it, put the archived file's contents back into `list.json`.

## Store key rule

- One key, for `family-christmas-list-data` only. No other repos, no extra permissions.
- Give that key to parent phones. Avoid putting it on a kid's phone if that phone can still add wishes another way.
- If a kid's phone must connect, that phone can read and change the list file. It still cannot read bought, claimed, or hidden items without the parent passcode.
- If a phone is lost, revoke the key on GitHub and connect the remaining phones with a new one.
- This is not a login. Do not add a real account system unless the family asks for one.

Chrome on Android may say the app is already installed because other sites on `brandnu76.github.io` are installed. Use **Create shortcut** if Install is blocked.

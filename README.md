# RideRent - Motorcycle Rental & Delivery Management System

**Group:** 05  
**Section:** K  
**Semester:** Fall 26-27

RideRent is a web-based system for motorcycle rental and delivery in Dhaka. It serves five roles:
Admin, Customer, Rental Manager, Delivery Staff and Maintenance Staff.

## Team

| Name | Student ID | Module |
|---|---|---|
| Sharfuddin Asif | 24-57506-2 | Admin |
| Saimun Haque Fahim | 24-57574-2 | Customer |
| Saiham Yousuf | 24-57515-2 | Rental Manager |
| Toufik Rahman | 24-57546-2 | Delivery Staff |
| Sohan Ahmed | 24-57545-2 | Maintenance Staff |

## Branches

| Branch | Purpose |
|---|---|
| `main` | Final, tested and reviewed work |
| `stage` | Testing before release to `main` |
| `dev` | Integration of all feature branches |
| `feature/T-xx` | One branch per Trello card (T-xx is the card serial) |

## Workflow

1. Take a card from the Trello board and give it a serial (T-01, T-02, ...). Move it to **In Progress**.
2. Create `feature/T-xx` from an updated `dev`.
3. Add `T-xx.txt` (serial, user story, acceptance criteria), a section in `PROJECT_FEATURES.md` and a line in `CHANGELOG.md`.
4. Push the branch and open a pull request into `dev`. Another member reviews and tests it before merging.
5. After the merge, update local `dev` and move the card to **Done**.

See `PROJECT_FEATURES.md` for the features and `CHANGELOG.md` for the history of changes.

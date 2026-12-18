# Bug-Reporting

**Environment:** Windows, Google Chrome (desktop)

## Files

| File | Description |
|---|---|
| `Bug Report .xlsx` | Bug reports (sheet 1) and release notes (sheet 2) |
| Screenshots (`BUG-xxx.png`) | Evidence for each bug |

## Websites Tested

| Website | URL | Bugs |
|---|---|---|
| TutorialsNinja | https://tutorialsninja.com/demo | 5 |
| ParaBank | https://parabank.parasoft.com/parabank | 4 |
| OpenCart | https://demo.opencart.com | 4 |
| OrangeHRM | https://opensource-demo.orangehrmlive.com | 3 |
| Buggy Cars Rating | https://buggy.justtestit.org | 9 |
| **Total** | | **25** |

## Bugs by Severity

High: 3 · Medium: 7 · Low: 15

## Bug List

| Bug ID | Website | Summary | Severity | Priority |
|---|---|---|---|---|
| BUG-001 | TutorialsNinja | Browser tab title shows placeholder 'Your Store' instead of store name | Low | Low |
| BUG-002 | TutorialsNinja | Contact phone number is a placeholder '123456789' | Medium | Medium |
| BUG-003 | TutorialsNinja | MP3 Players menu shows placeholder sub-categories 'test 4' to 'test 24' | Medium | Medium |
| BUG-004 | TutorialsNinja | Featured product descriptions are cut in the middle of words | Low | Low |
| BUG-005 | TutorialsNinja | Brand carousel shows brands not sold in the electronics store | Low | Low |
| BUG-006 | ParaBank | 'Withdraw Funds' link opens a technical WSDL (XML) file | High | High |
| BUG-007 | ParaBank | 'Bill Pay' link opens a technical WADL (XML) file | High | High |
| BUG-008 | ParaBank | 'Solutions' menu item is not clickable | Medium | Low |
| BUG-009 | ParaBank | Missing space in footer text 'Visit us at:www.parasoft.com' | Low | Low |
| BUG-010 | Buggy Cars Rating | Footer shows outdated copyright year '© 2016' | Low | Low |
| BUG-011 | Buggy Cars Rating | Technical exception text 'InvalidPasswordException' shown to user on registration | Medium | Medium |
| BUG-012 | Buggy Cars Rating | Password rules are not shown before the user submits the form | Low | Medium |
| BUG-013 | Buggy Cars Rating | Register form is still shown after the user has logged in | Low | Low |
| BUG-014 | Buggy Cars Rating | Two sections on the Profile page have the same title 'Additional Info' | Low | Low |
| BUG-015 | Buggy Cars Rating | 'Hi, <name>' greeting looks like a link but shows a 'not-allowed' cursor | Low | Low |
| BUG-016 | Buggy Cars Rating | User's profile data is still shown on the Profile page after logout | High | High |
| BUG-017 | Buggy Cars Rating | Empty comment is saved and shown in the Comments column | Low | Medium |
| BUG-018 | Buggy Cars Rating | Model name 'AVENTADOR' is in capital letters unlike other models | Low | Low |
| BUG-019 | OrangeHRM | Username field is cleared after a failed login | Low | Low |
| BUG-020 | OrangeHRM | Vague error message 'Invalid' in Employee Name field (Search and Add User) | Low | Medium |
| BUG-021 | OrangeHRM | Dates shown in confusing 'YYYY-DD-MM' format (e.g. '2026-24-12') | Medium | Medium |
| BUG-022 | OpenCart | Contact phone number is a placeholder '123456789' | Medium | Medium |
| BUG-023 | OpenCart | Product page says 'Pre-Order' and allows Add to Cart, but the cart says the product is not in stock | Medium | Medium |
| BUG-024 | OpenCart | Eco Tax label shows '(-2.00)' but $2.00 is added to the total | Low | Medium |
| BUG-025 | OpenCart | Cart title shows weight '0.00kg' for a tablet | Low | Low |

Full details (steps to reproduce, expected and actual results, status) are in the Excel file.

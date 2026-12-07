# Software Requirements Specification (SRS)
## Online Library System

**Version:** 1.0  
**Date:** 07 December 2026  
**Author:** Raheema Abdul Majeed

---

## 1. Version History

| Version | Date | Description |
|---|---|---|
| 0.1 | 07-Dec-2026 | Initial draft of 13 requirements |
| 1.0 | 07-Dec-2026 | Approved baseline of 13 requirements |

## 2. Project Overview

The Online Library System will help library members search for books, borrow and return books, and manage their library accounts. Librarians will be able to manage book records and track book availability.

## 3. Functional and Non-Functional Requirements

| ID | Requirement Description | Source | Priority | Acceptance Criteria |
|---|---|---|---|---|
| REQ-001 | The system shall allow visitors to register as members using their name, member ID, and email. | Librarian interview | Must | Duplicate member IDs are rejected, and a confirmation email is sent. |
| REQ-002 | The system shall allow registered members to log in using their email and password. | Student survey | Must | After 3 failed login attempts, the account is locked for 15 minutes. |
| REQ-003 | The system shall allow members to search the catalogue by book title, author, or ISBN. | Student survey | Must | Partial title searches return matching books. If no books match, "No results found" is displayed. |
| REQ-004 | The system shall allow registered members to borrow up to 5 books at a time. | Librarian interview | Must | The system refuses a 6th book and displays an appropriate message. |
| REQ-005 | The system shall allow librarians to record returned books and mark them as available. | Issue-desk observation | Must | After a book is returned, its status appears as Available in search results. |
| REQ-006 | The system shall set a loan period of 14 days and display the due date to members. | Library policy document | Must | The due date is calculated as the borrow date plus 14 days and shown on the borrow confirmation. |
| REQ-007 | The system shall calculate a fine of Rs. 20 per day for each overdue day after a 3-day grace period. | Workshop | Should | Fine = Rs. 20 × (days late − 3), with a minimum of Rs. 0. A book returned 5 days late has a fine of Rs. 40. |
| REQ-008 | The system shall send members an email reminder 2 days before the book due date. | Student survey | Should | An email reminder is sent 48 hours before the due date. |
| REQ-009 | The system shall allow members to reserve books that are currently on loan. | Student survey | Should | Members are notified when the reserved book is returned. The reservation is held for 2 days. |
| REQ-010 | The system shall allow librarians to add, edit, and remove catalogue records. | Librarian interview | Must | A new catalogue record appears in search results immediately after saving. |
| REQ-011 | The system shall display catalogue search results within 3 seconds for 95% of queries when the catalogue contains up to 50,000 records. | Workshop with IT team | Should | A load test confirms that the 95th percentile response time is 3 seconds or less. |
| REQ-012 | The system shall suggest up to 5 books to members based on their borrowing history. | Workshop | Could | Suggested books do not include books the member has already borrowed. |
| REQ-013 | The system may provide a native mobile application for library members in a future release. | Student survey | Won't this release | Not applicable to the current release. This requirement is deferred to a future release. |

## 4. Requirement Status

| Requirement ID | Status |
|---|---|
| REQ-001 to REQ-012 | Approved |
| REQ-013 | Deferred |

## 5. Baseline Information

**Baseline Version:** 1.0  
**Baseline Date:** 07 December 2026  
**Total Requirements:** 13  
**Approved Requirements:** 12  
**Deferred Requirements:** 1  

This document represents the approved baseline for the Online Library System requirements.
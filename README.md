# Schoolsera

[![CI](https://github.com/KAREEMALMOSAFII/schoolsera/actions/workflows/ci.yml/badge.svg)](https://github.com/KAREEMALMOSAFII/schoolsera/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A backend for an online-courses platform in the style of Udemy: authors publish courses made of lectures and video resources, students sign up, pay through PayPal and watch. Built with Spring Boot 3, PostgreSQL and JWT.

This is a learning project, so the README says plainly what works and what is still a draft (see [Status](#status)).

## Stack

Java 17, Spring Boot 3.2, Spring Security with JWT, Spring Data JPA and Specifications, PostgreSQL, PayPal REST SDK, Spring Mail, Bucket4j and Resilience4j, Actuator with Prometheus metrics, Lombok, Maven.

## What it does

- **Two kinds of user.** `BaseUser` holds the account (email, password, role); `Author` and `Student` extend it with their own data. Roles are `AUTHOR`, `SIMPLE_STUDENT` and `ULTIMATE_STUDENT`, with author permissions defined in `RolesAndPermission`.
- **Registration with email confirmation.** A confirmation code is emailed on sign-up and can be regenerated.
- **Courses, lectures and resources.** Authors create and delete courses and lectures and upload videos; courses can be searched by title with a JPA `Specification`.
- **Video streaming.** Videos are streamed back as `video/mp4` through a reactive `Mono<Resource>`. Uploads are processed with `@Async`.
- **Payments.** A PayPal sandbox flow with create, success, cancel and error endpoints.
- **Wallet.** Students can add money to a balance and add courses to their account.
- **Observability.** Actuator exposes `health`, `info`, `metrics` and `prometheus`.

## Endpoints

| Area | Path |
| --- | --- |
| Accounts | `POST /BaseUser/Author/Register`, `/BaseUser/Student/Register`, `/BaseUser/Login`, `/BaseUser/send_Confirmation_Code`, `/BaseUser/Regenerate_Confirmation_Code`, `/BaseUser/changePassword`, `/BaseUser/Edit_Profile`; `GET /BaseUser/MyProfile` |
| Author | `POST /Author/Create_Course`, `/Author/Create_Lecture`, `/Author/upload_vid`; `DELETE /Author/Delete_Course`, `/Author/Delete_Lecture`; `POST /Author/delete_vid` |
| Courses | `GET /Course/get_All_Courses`, `/Course/Get_Course_By_Name`, `/Course/Get_Course_By_Id` |
| Lectures | `GET /Lecture/Get_One_Lecture`, `/Lecture/Get_All_Course_Lecture`, `/Lecture/Get_Lectures_By_Name` |
| Student | `POST /Student/Add_Course_To_my_account`, `/Student/add_money_to_myaccount`; `GET /Student/Get_My_Courses` |
| Video | `GET /Resources/stream` |
| Payment | `POST /payment/create`; `GET /payment/success`, `/payment/cancel`, `/payment/error` |
| Mail | `POST /mail/send/{mail}` |

## Run it

You need JDK 17 and Docker.

```bash
cp .env.example .env          # then fill in the values
docker compose up -d          # PostgreSQL on :5777
set -a; source .env; set +a   # export the values for the app
./mvnw spring-boot:run        # http://localhost:8070
```

Everything secret is read from environment variables (see `.env.example`): the database password, the JWT key, PayPal credentials, the SMTP account and the Backblaze key. The app will not start until `DATASOURCE_PASSWORD` and `JWT_SECRET_KEY` are set. The schema is created on start (`ddl-auto=create-drop`), so data does not survive a restart.

## Status

This was built to learn, and some parts are unfinished:

- **Authorization is enforced.** Registration, confirmation codes, login, the PayPal browser redirects (`/payment/**`) and `/actuator/health` are public. `/Author/**` needs the `AUTHOR` role, `/Student/**` a student role, and everything else a valid JWT. This was switched on without an end-to-end test against a live database, so treat the exact rule set as the first thing to verify.
- **Videos are stored in PostgreSQL** (a `@Lob` byte array on `Resources`), not in object storage. A Backblaze B2 client bean is configured but the upload path does not use it yet.
- **PayPal.** Checkout and payment execution run against the sandbox, but the success callback still adds a hard-coded course (id 1) and `/Student/Add_Course_To_my_account` uses a fixed 10 USD placeholder amount. Neither is tied to the course the student chose yet.
- **Tests.** There is only the empty context-load test.
- The sample videos in `src/main/resources/videos` (about 50 MB) are only demo data.

## Project layout

```
src/main/java/com/example/security/
├── Controller/        BaseUser, Author, Student, Course, Lecture, Resources
├── Service/           business logic, async upload, video streaming
├── Models/            Author, BaseUser, Course, Lecture, Resources, Student
├── Repository/        Spring Data repositories
├── Specification/     course search by title
├── Security/          JWT service and filter, security configuration, token store
├── RolesAndPermission/  roles and author permissions
├── Paypal/            PayPal configuration, service and controller
├── email/             confirmation-code emails
├── Caching/, auditing/, configuration/, ExceptionHandler/, Validator/
```

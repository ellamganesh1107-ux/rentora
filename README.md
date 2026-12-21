# Rentora

[Open Rentora](https://rentora-find-your-next-home.ai.studio/) · Rental housing web app

Rentora helps people look for rental homes. I built the app in Google AI Studio, connected it to Supabase and enabled Google sign-in.

## How I tested the connection

The first database requests timed out after ten seconds. I checked each part of the connection separately to find out whether the app could reach Supabase and read data.

| Check | Result after reconnecting |
| --- | --- |
| REST API | HTTP 200 with an empty result |
| Supabase JavaScript client | Query completed and returned zero rows |
| Authentication | Guest session initialized and Google sign-in worked on the published site |

An empty result showed that the request completed. It did not establish whether rental listings were available to a signed-in user.

## Repository contents

This page documents the published app. Source files are not included.

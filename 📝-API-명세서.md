# 음악 캘린더 API Documentation

음악 캘린더 서비스의 API 문서를 담고 있습니다.  

---

## Overview

- **Title:** 음악 캘린더 API  
- **Description:** 음악 캘린더 서비스에 관한 API 문서화  
- **Version:** 1.0.0  
- **Base URL:** `http://localhost:8080/api/v1`  
- **Security:** JWT (Bearer 토큰 사용)

---

## Endpoints

### Users

| HTTP Method | URL                 | Summary             | Description                                      |
|-------------|---------------------|---------------------|--------------------------------------------------|
| PUT         | `/user/userIntro`   | 자기소개 변경 api   | 현재 로그인한 유저의 자기소개를 수정한다.         |
| PUT         | `/user/profileName` | 이름 변경 api       | 현재 로그인한 유저의 이름을 수정한다.             |
| POST        | `/user/refresh`     | jwt 재발급 api      | 리프레시 토큰을 이용한 jwt를 재발급 한다.         |
| POST        | `/user/image`       | 이미지 변경 api     | 현재 로그인한 유저의 프로필 사진을 변경한다.       |
| GET         | `/user/{user-id}`   | 유저 조회 api       | 아이디가 `user-id`인 유저의 정보를 조회한다.       |
| GET         | `/user/spotify-token` | Spotify Token 반환 | 쿠키에 존재하는 Spotify Token 반환한다.         |
| GET         | `/user/search`      | 유저 검색 api       | 이름과 닉네임으로 유저를 검색한다.                |
| GET         | `/user/getUsers`    | 유저 정보 api       | 현재 로그인한 유저의 정보를 가져온다.             |
| GET         | `/user/byToken`     | 유저 조회 api       | 현재 로그인한 유저의 정보를 조회한다.             |
| GET         | `/user/byCookie`    | 유저 조회 api       | 현재 로그인한 유저의 정보를 조회한다.             |
| PATCH       | `/user/calendar-visibility` | 캘린더 공개 설정 변경 api | 현재 로그인한 유저의 캘린더 공개 설정을 변경한다. |
---

### Notification

| HTTP Method | URL                                             | Summary           | Description                                  |
|-------------|-------------------------------------------------|-------------------|----------------------------------------------|
| PUT         | `/notifications/{notification-id}/modify`     | 알림 시간 변경    | 알림 시간 변경                               |
| PATCH       | `/notifications/update`                         | 알림 설정         | 이메일, 푸시알림 설정 업데이트               |
| GET         | `/notifications`                                | 전체 알림 조회    | 모든 사용자의 알림 목록 조회                 |
| GET         | `/notifications/{notification-id}`              | 알림 단건 조회    | 알림 단건 조회                               |
| GET         | `/notifications/modify`                         | 변경할 알림 조회  | 알림 시간을 변경 가능한 목록만 조회         |
| GET         | `/notifications/lists`                          | 사용자의 알림 조회 | 한 사용자의 알림 목록 조회                   |

---

### NotificationList

| HTTP Method | URL                                                    | Summary                | Description                                          |
|-------------|--------------------------------------------------------|------------------------|------------------------------------------------------|
| DELETE      | `/notification-lists/{notificationList-id}`            | 알림 삭제              | 알림리스트에서 선택한 알림 삭제                      |
| PATCH       | `/notification-lists/{notificationList-id}`            | 알림 읽음 처리 단건     | 선택한 알림의 읽음 처리                               |
| PATCH       | `/notification-lists/mark-all-read`                    | 모든 알림 읽음 처리      | 사용자의 모든 알림의 읽음 처리                        |
| GET         | `/notification-lists`                                  | 사용자의 알림리스트 조회  | 현재 로그인한 사용자가 받은 알림리스트 조회          |

---

### Subscription

| HTTP Method | URL              | Summary             | Description                       |
|-------------|------------------|---------------------|-----------------------------------|
| POST        | `/push/subscribe` | 푸시 구독 정보 저장  | 사용자의 푸시 구독 정보 저장       |

---

### Music

| HTTP Method | URL                                                 | Summary                           | Description                                                           |
|-------------|-----------------------------------------------------|-----------------------------------|-----------------------------------------------------------------------|
| GET         | `/music/spotify/{id}`                                | ID로 Spotify 음악 검색            | Spotify에서 특정 ID의 음악을 검색하여 반환                           |
| POST        | `/music/spotify/{id}`                                | ID로 Spotify 음악 저장            | Spotify에서 특정 ID의 음악 정보를 가져와 DB에 저장                     |
| POST        | `/music/save-all`                                    | 음악 리스트 저장                  | 요청받은 음악 리스트를 저장하며, 장르 정보가 없을 경우 Spotify에 조회하여 업데이트 |
| GET         | `/music`                                            | 모든 음악 목록 조회               | 현재 DB에 저장된 모든 음악 정보를 조회                               |
| GET         | `/music/{id}`                                       | 특정 ID의 음악 조회               | DB에서 특정 ID에 해당하는 음악 정보를 반환                            |
| DELETE      | `/music/{id}`                                       | 특정 ID의 음악 삭제               | DB에서 특정 ID에 해당하는 음악 정보를 삭제                            |
| GET         | `/music/spotify/search`                             | 키워드로 Spotify 음악 검색         | Spotify에서 특정 키워드로 검색하여 해당되는 음악 리스트 반환            |
| GET         | `/music/spotify/artist/{artistId}/top-tracks`       | 특정 아티스트의 인기곡 조회         | Spotify에서 특정 아티스트의 인기곡 리스트를 반환                        |
| GET         | `/music/recent/random/{userId}`                     | 최근에 추가된 음악 중 랜덤한 곡 반환  | 특정 사용자의 최근 추가된 음악 중 랜덤으로 선택하여 반환                 |

---

### Calendar

| HTTP Method | URL                                                 | Summary                    | Description                                                                                          |
|-------------|-----------------------------------------------------|----------------------------|------------------------------------------------------------------------------------------------------|
| GET         | `/calendar`                                         | 먼슬리 캘린더 조회 api      | 현재 로그인 하고 있는 유저 또는 헤더의 `Calendar-Owner-Id`와 동일한 아이디를 갖는 유저의 먼슬리 캘린더 조회  |
| POST        | `/calendar`                                         | 캘린더 생성 api            | 현재 로그인 하고 있는 유저의 캘린더 생성                                                             |
| PUT         | `/calendar/{calendar-date-id}/music`                | 음악 기록 수정 api         | 현재 인증된 유저의 특정 캘린더 날짜에 대한 음악 기록 수정                                               |
| PATCH       | `/calendar/{calendar-date-id}/memo`                 | 메모 기록 수정 api         | 현재 인증된 유저의 특정 캘린더 날짜에 대한 메모 기록 수정                                                |
| GET         | `/calendar/{calendar-date-id}`                      | 캘린더 조회 api            | 현재 로그인 하고 있는 유저의 캘린더 조회                                                             |

---

### Recap

| HTTP Method | URL      | Summary          | Description                         |
|-------------|----------|------------------|-------------------------------------|
| GET         | `/recap` | 전체 기록 조회   | 사용자의 음악 기록 목록 조회        |

---

### Follows

| HTTP Method | URL                             | Summary               | Description                                          |
|-------------|---------------------------------|-----------------------|------------------------------------------------------|
| POST        | `/follows/{user-id}`             | 팔로우 생성 api           | user-id에게 팔로우를 요청한다.              |
| DELETE      | `/follows/{user-id}`             | 팔로우 삭제 api          | user-id에게 팔로우를 취소한다.              |
| GET         | `/follows/following/{user-id}`   | 팔로잉 목록 조회 api      | user-id의 팔로잉 목록을 조회한다.              |
| GET         | `/follows/follower/{user-id}`    | 팔로워 목록 조회 api      | user-id의 팔로워 목록을 조회한다.              |
| GET         | `/follows/count/{user-id}`       | 팔로잉, 팔로워 수 조회 api | user-id의 팔로잉, 팔로워 수를 조회한다.      |
| GET         | `/follows/check/{user-id}`       | 맞팔로우 확인 api        | user-id와 맞팔로우 여부를 확인한다.         |






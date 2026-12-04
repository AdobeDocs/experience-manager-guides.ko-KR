---
title: AEM GUIDES - API
description: 컨텐츠 supply chain을 AEM Guides REST API 및 Java SDK과 연결하여 컨텐츠 수집, 번역, 게시 및 자산 후처리를 자동화하는 방법에 대해 알아봅니다
feature: Developer Tools, APIs
role: Developer, Admin, Leader
source-git-commit: 8c50bc1d9bac7fa3ce07a3313458110fb5330727
workflow-type: tm+mt
source-wordcount: '411'
ht-degree: 0%

---

# AEM Guides API와 컨텐츠 supply chain 연결

AEM Guides API를 통해 콘텐츠 라이프사이클의 모든 단계를 자동화하는 방법을 알아봅니다. 이 세션에서는 Swagger UI와 AEM Guides Java SDK의 AEM Guides REST API를 살펴보고 DITA 콘텐츠를 수집하고, 번역을 조정하고, 출력을 생성하고, 에셋 후처리를 실행하는 엔드투엔드 데모를 살펴봅니다. 또한 장기 실행 작업이 상태를 보고하고 AEM Guides 상단에 사용자 정의 통합, 대시보드 및 파이프라인을 구축하기 위한 실용적인 팁을 공유하는 방법에 대해서도 다룹니다.

## 세션 개요

이 세션에서는 AEM Guides API를 사용하여 콘텐츠 수집, 번역, 게시 및 에셋 후처리를 자동화하는 방법에 대해 알아봅니다.

## 세션 레코딩

>[!VIDEO](https://video.tv.adobe.com/v/3509172/java-api-guides-api-rest-api)

## 강조 표시

- **날짜** - 2026년 11월 30일
- **기간** - 60분
- **대상** - 고객, 파트너 및 Adobe 직원

## 핵심 사항

이 세션에서는 다음 작업을 수행할 수 있습니다.

- 콘텐츠 라이프사이클 전반의 AEM Guides API 기능 이해
- Swagger UI(`<aem-url>/libs/fmdita/clientlibs/api-docs/index.html`)에서 REST API를 탐색하고 시도하는 방법을 알아봅니다.
- AEM 프로젝트에서 REST API를 사용할 시점과 Java SDK을 사용할 시점을 파악합니다
- 콘텐츠 수집 자동화: 주제 및 맵 만들기 또는 업로드, XML 유효성 검사 및 버전 만들기
- 번역 오케스트레이션: 언어를 선택하고 번역 프로젝트를 제작하며 번역 상태 추적
- 게시 자동화: 출력 사전 설정을 만들고 출력을 생성하며 생성 상태를 추적합니다
- 자산 후처리를 트리거하고 유틸리티 API를 사용하여 상태 확인

## 관련 리소스

- 세션 데모에 사용된 **[Postman 컬렉션을 다운로드](./assets/aem-guides-api-demo-postman.zip)**&#x200B;합니다. 이 안내서에서는 콘텐츠 수집, 번역, 게시 및 에셋 후처리를 다룹니다. 또한 샘플 DITA 콘텐츠, Postman 환경 및 설치 단계와 함께 추가 정보를 포함합니다.
- **AEM Guides API 설명서** - [Experience League](https://experienceleague.adobe.com/ko/docs/experience-manager-guides/using/api-reference/introduction)
- **AEM Guides용 Java SDK(온-프레미스)** - [Maven Central](https://central.sonatype.com/artifact/com.adobe.aem/aem-guides-sdk-api/overview)의 `com.adobe.aem:aem-guides-sdk-api` 및 [Javadoc 참조](https://javadoc.io/doc/com.adobe.aem/aem-guides-sdk-api/latest/index.html)
- [Maven Central](https://central.sonatype.com/artifact/com.adobe.aem/aem-dox-sdk-api/overview) 및 [Javadoc 참조](https://javadoc.io/doc/com.adobe.aem/aem-dox-sdk-api/latest/index.html)의 **AEM Guides as a Cloud Service용 Java SDK** - `com.adobe.aem:aem-dox-sdk-api`
- **커뮤니티 포럼** - Experience League에서 세션별 커뮤니티 상호 작용을 보려면 [AEM Guides 포럼](https://experienceleaguecommunities.adobe.com/t5/experience-manager-guides/bd-p/xml-documentation-discussions?profile.language=ko)을 방문하십시오.

## 연락처

문의 사항은 <techcomm@adobe.com>(으)로 전자 메일을 보내세요.

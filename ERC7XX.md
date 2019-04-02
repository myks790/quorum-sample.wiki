## EIP status : Draft
## ERC725v1 : Proxy Identity
블록체인 ID를 설정하기 위한 키 관리 및 실행을 위한 프록시 계약.

* 키 : 암호 공개 키 또는이 ID와 연관된 계약 주소


## ERC725v2 : Proxy Account
간단한 프록시 계정을위한 표준 인터페이스.

## ERC734 : Key Manager
블록 체인 프록시 계정의 키 관리 계약.

## ERC735 : Claim Holder
클레임 추가, 제거 및 보유에 대한 표준 기능을 설명합니다. 
클레임은 제 3자 (발행자)로부터 증명할 수 있거나 스스로 증명할 수 있습니다.

---
## 용어 정리 [(참고)](https://w3c.github.io/vc-use-cases/#terminology)
* Claim <br/>
    A statement made by an entity about an identity profile. <br/>
* entity <br/>
    사람, 조직, 개념 또는 장치와 같이 뚜렷하고 독립적인 존재를 가진 것. <br/>
* identity profile <br/>
    특정 엔티티를 식별하는 데 사용할 수있는 일련의 정보. <br/>
    엔티티는 그와 관련된 여러 신원 프로파일을 가질 수있다. <br/>
* issuer <br/>
    자격 증명을 생성 하고 특정 소유자와 연결 하는 엔터티. <br/> 
* holder <br/>
    특정 자격 증명을 관리 하는 엔티티. <br/> 


---
현재 샘플 코드는 ERC725v1 구현

190326에 v2로 변경 <br/>
erc725v2 => erc725 <br/>
erc725v1 => erc734 <br/>

---

## 자세한 내용
* [EIP725v1](https://github.com/ethereum/EIPs/blob/ede8c26a77eb1ac8fa2d01d8743a8cf259d8d45b/EIPS/eip-725.md) 참고
* [EIP725v2](https://github.com/ethereum/EIPs/blob/d970b2385eb1bf668c486c39eafcee2829808e02/EIPS/eip-725.md) 참고
* [EIP734](https://github.com/ethereum/EIPs/issues/734) 참고
* [EIP735](https://github.com/ethereum/EIPs/issues/735) 참고


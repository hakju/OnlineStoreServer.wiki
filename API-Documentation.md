# API 명세
> iOS Online API Documentation

base_url : https://hakju-online-store.herokuapp.com/

## 제품 목록 불러오기 
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/products` | GET    | 제품 목록                               |

### Response
| 파라미터      | 타입 | 설명 |
|-----------------|--------|------------------------|
| `page` | Number    | 페이지의 서수 |
| `products` | Object Array    | 제품들을 담는 배열 |
|-----------------|--------|-------------------------|
| `id` | Number    | 불러올 제품의 고유한 id |
| `title` | String    | 불러올 제품의 이름 |
| `price` | Number    | 불러올 제품의 값 |
| `stock` | Number   | 불러올 제품의 수량 |
| `thumbnails` | String   | 불러올 제품의 썸네일 |

### Response Sample Code
```json
[
        {
            "page": 1,
            "products": [
                {
                    "id": 1,
                    "title": "MacBook Air",
                    "price": 1290000,
                    "stock": 10,
                    "thumbnails": "https://www.apple.com/v/macbook-air/j/images/overview/macbook_air__cvqhw0f6aq82_large_2x.jpg",
                },
                {
                    "id": 2,
                    "title": "MacBook Pro 13형",
                    "price": 1690000,
                    "stock": 10,
                    "thumbnails": "https://www.apple.com/v/macbook-air/j/images/overview/macbook_pro_13__dyvyq7bfsrau_large_2x.jpg",
                },
                {
                    "id": 3,
                    "title": "MacBook Pro 16형",
                    "price": 3190000,
                    "stock": 10,
                    "thumbnails": "https://www.apple.com/v/macbook-air/j/images/overview/macbook_pro_16__gftycg348kii_large_2x.jpg",
                }
            ]
        }
]
```
<br/>

## 제품 상세 조회하기
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/product/:id` | GET    | 제품 목록                               |

### Response
| 파라미터      | 타입 | 설명 |
|-----------------|--------|------------------------|
| `id` | Number    | 불러올 제품의 고유한 id 값 |
| `title` | String    | 불러올 제품의 이름 |
| `price` | Number    | 불러올 제품의 값 |
| `stock` | Number   | 불러올 제품의 수량 |
| `description` | String    | 추가할 제품의 설명 |
| `images` | String Array   | 추가할 제품의 이미지들 |

### Response Sample Code
```json
[
        {
            "id": 1,
            "title": "MacBook Air",
            "price": 1290000,
            "stock": 10,
            "description": "Air의 흐름을 바꾸다. <br/> 가장 얇고 가벼운 MacBook이 Apple M1 칩으로 완전히 새롭게 탈바꿈했습니다. 최대 3.5배 빨라진 CPU. 최대 5배 빨라진 GPU. 머신 러닝을 전보다 최대 9배 빠른 속도로 구동해주는 최첨단 Neural Engine. MacBook Air 사상 가장 긴 배터리 사용 시간. 그리고 조용한 팬리스 디자인까지. 이토록 놀라운 파워를 이토록 뛰어난 휴대성에 담아 최초로 선보입니다.",
            "images": [
                          "https://www.apple.com/v/macbook-air/j/images/overview/display/retina_hero_screen__33bifaqqnv6e_large_2x.jpg",
                          "https://www.apple.com/v/macbook-air/j/images/overview/machine_learning__d8u6dxf5xawm_large_2x.png",
                          "https://www.apple.com/kr/macbook-air/j/images/overview/camera_hero_screen__caeyynhk0daq_large_2x.png",
                          "https://www.apple.com/kr/macbook-air/j/images/overview/magic_keyboard__pewz4toce72a_large_2x.jpg"
            ]
        }
]
```
<br/>

## 제품 추가하기
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/product` | POST    | 제품 추가하기                               |

## Request
| 파라미터      | 타입 | 필수여부 | 설명 |
|-----------------|--------|------|------------------------|
| `title` | String    | Y | 추가할 제품의 이름 |
| `price` | Number    | Y | 추가할 제품의 값 |
| `stock` | Number    | Y | 추가할 제품의 수량 |
| `description` | String    | N | 추가할 제품의 설명 |
| `images` | String Array   | N | 추가할 제품의 이미지들 |
| `password` | String   | Y | 추가할 제품의 고유의 암호 |

## Response Sample Code

제품 추가 성공 시 201 Created

제품 추가 실패 (필수인 파라미터없이 요청시)
```
400 Bad Request
{
    "error": true,
    "reason": "(title, price, stock, password) is required"
}
```

## 제품 수정하기
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/product/:id` | PATCH    | 제품 수정하기                               |

## Request
| 파라미터      | 타입 | 필수여부 | 설명 |
|-----------------|--------|------|------------------------|
| `id` | Number    | Y | 수정할 제품의 고유한 id |
| `title` | String    | N | 수정할 제품의 이름 |
| `price` | Number    | N | 수정할 제품의 값 |
| `stock` | Number    | N | 수정할 제품의 수량 |
| `description` | String    | N | 수정할 제품의 설명 |
| `images` | String Array   | N | 수정할 제품의 이미지들 |
| `password` | String   | Y | 수정할 제품의 고유의 암호 |

### Response Sample Code
수정 성공 204 No Content

수정 실패( 유효하지 않은 id 값 - type 이 integer 가 아님 )
```json
400 Bad Request
{
    "error": true,
    "reason": "Id is not integer"
}
```

수정 실패 ( 유효하지 않은 id 값 - 없는 id )
```json
404 Not Found
{
    "error": true,
    "reason": "Not Found"
}
```

수정 실패 ( 일치하지 않는 id와 password )
```json
404 Not Found
{
    "error": true,
    "reason": "Do not match id and password"
}
```


## 제품 삭제하기
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/product/:id` | DELETE    | 제품 삭제하기                               |

## Request
| 파라미터      | 타입 | 설명 |
|-------------|-----|-------------------|
| `id` | Number   | 삭제할 제품의 고유한 id |
| `password` | String    | 삭제할 제품의 암호 |

## Response Sample Code
삭제 성공 204 No Content

삭제 실패( 유효하지 않은 id 값 - type 이 integer 가 아님 )
```
400 Bad Request
{
    "error": true,
    "reason": "Id is not integer"
}
```

삭제 실패 (유효하지 않은 id 값 - 없는 id )
```
404 Not Found
{
    "error": true,
    "reason": "Not Found"
}
```
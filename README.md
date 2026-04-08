# TÀI LIỆU DUYỆT KÝ SỐ BÀ RỊA
> - *LIS Lấy token để thực thi xác thực các API bên dưới
> - *Vui lòng xem JSON ví dụ bên dưới*
## 1. API Get Token:
- Endpoint: [http://api-url/api/token/login](http://api-url/api/token/login)
- Method: GET
- Header:
      Authorization Basic SElTOmxpc3huOmxpc3hu
  > Trong đó đoạn base64 sẽ là thông tin HIS:lisxn:lisxn


**Response example**
```json
{
    {
    "Data": {
        "ValidAddress": "192.168.1.200",
        "TokenCode": "ca9c51cc097d4cb42c04794a10214f44fe761362b67b1a2a02029f54fcd4f8af",
        "RenewCode": "57ff74f0949983921a5be40fcbde4b6a626dcf96ebad681272f7b255e22db97857ff74f0949983921a5be40fcbde4b6a626dcf96ebad681272f7b255e22db978",
        "LoginTime": "2026-04-08T13:14:06.9601425+07:00",
        "ExpireTime": "2026-04-15T13:14:06.9601425+07:00",
        "LoginAddress": "192.168.1.200",
        "User": {
            "LoginName": "lisxn",
            "UserName": "Labconn Test",
            "ApplicationCode": "HIS",
            "GCode": null,
            "Email": null,
            "Mobile": "0123456789"
        },
        "VersionApp": "",
        "MachineName": "",
        "LastAccessTime": "2026-04-08T13:14:06.9601425+07:00",
        "AuthorSystemCode": null,
        "AuthenticationCode": null,
        "RoleDatas": [
            {
                "RoleCode": "HIS",
                "RoleName": "HIS"
            }
        ]
    },
    "Success": true,
    "Param": null
}
}
```
## 2. Get Thông Tin Người Ký:
- Endpoint: [http://api-url/api/EmrSigner/Get](http://api-url/api/EmrSigner/Get)
- Method: GET
- Header:
    Authorization: Bearer TokenCode 

**Header example**
*Header*
```
Authorization:Bearer eyJhbGciOiJBMTI4Q0JDLUhTMjU2IiwidHlwIjoiSldUIiwia2lkIjoicW8zRTlISVE1SWh0N2U4dktoRzJtc1hhNHJNVUFrTUQifQ.eyJ1c2VybmFtZSI6InBob25nY2hhdWxhYl9hcGkiLCJyb2xlIjoiYWRtaW4iLCJuYmYiOjE3MDU0ODg4MTMsImV4cCI6MTcwNTQ5MjQxMywiaXNzIjoicGhvbmdjaGF1bGFiX2FwaSIsImF1ZCI6ImFwaSJ9.emskgyawz3TLaCuJxhytw0hC3UGd0HV7qz34QYSwW_c
```
**Response example**
```json
{
    "Data": [
        {
            "ID": 770,
            "CREATE_TIME": 20250919161331,
            "MODIFY_TIME": 20251014104832,
            "CREATOR": "admin",
            "MODIFIER": "admin",
            "APP_CREATOR": "EMR",
            "APP_MODIFIER": "EMR",
            "IS_ACTIVE": 1,
            "IS_DELETE": 0,
            "GROUP_CODE": null,
            "LOGINNAME": "lisxn",
            "USERNAME": "Labconn Test",
            "TITLE": "Bác sĩ trưởng khoa",
            "DEPARTMENT_CODE": "KXN",
            "DEPARTMENT_NAME": "Khoa Xét nghiệm",
            "NUM_ORDER": 0,
            "SIGN_IMAGE": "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",
            "PCA_SERIAL": "11111111",
            "CMND_NUMBER": "22222222",
            "EMAIL": ".",
            "SCA_SERIAL": null,
            "PHONE": null,
            "HSM_USER_CODE": null,
            "SIGNATURE_DISPLAY_TYPE": 3,
            "SIGNALTURE_IMAGE_WIDTH": null,
            "PASSWORD": null,
            "SECRET_KEY": null,
            "MEDI_ORG_CODE": null,
            "IS_SYNC_CLOUD": null,
            "EMR_SIGN_ORDER": [],
            "EMR_SIGNER_FLOW": [],
            "EMR_TREATMENT": []
        }
    ],
    "Success": true,
    "Param": {
        "Messages": null,
        "BugCodes": null,
        "MessageCodes": [],
        "Start": 0,
        "Limit": 9999,
        "Count": 1,
        "ModuleCode": null,
        "LanguageCode": null,
        "Now": 0,
        "HasException": false
    }
}
```
*Bắt buộc trả về để thực hiện truyền thông tin người ký cho HIS*
```
  ID: Mã người ký
  LOGINNAME: userName Người ký
  USERNAME: Full name người ký
  SerialNumber: serial
```

## 3. Trình ký PDF:
- Endpoint: [http://api-url/api/EmrDocument/CreateAndSignHsm](http://api-url/api/EmrDocument/CreateAndSignHsm)
- Method: POST
- Header:
    Authorization: Bearer TokenCode 
- Body JSON: {}
  
**POST result example**

*Header*
```
Authorization:Bearer eyJhbGciOiJBMTI4Q0JDLUhTMjU2IiwidHlwIjoiSldUIiwia2lkIjoicW8zRTlISVE1SWh0N2U4dktoRzJtc1hhNHJNVUFrTUQifQ.eyJ1c2VybmFtZSI6InBob25nY2hhdWxhYl9hcGkiLCJyb2xlIjoiYWRtaW4iLCJuYmYiOjE3MDU0ODg4MTMsImV4cCI6MTcwNTQ5MjQxMywiaXNzIjoicGhvbmdjaGF1bGFiX2FwaSIsImF1ZCI6ImFwaSJ9.emskgyawz3TLaCuJxhytw0hC3UGd0HV7qz34QYSwW_c
```
*Ghi chú*
```json
  PointSign : thông tin vị trí trên phiếu
  TreatmentCode: Số hóa đơn
  DocumentTypeId : mặc định ký PDF
```

*Body*
```json
{
    "ApiData": {
        "Description": null,
        "PointSign": {
            "CoorXRectangle": 480,
            "CoorYRectangle": 522,
            "PageNumber": 1,
            "MaxPageNumber": 1,
            "TextPosition": 0,
            "TypeDisplay": 4
        },
        "DocumentName": "Phiếu kết quả thường qui",
        "TreatmentCode": "000000110967",
        "DocumentTypeId": 22,
        "HisCode": "TREATMENT_CODE:000000110967 SERVICE_REQ_CODE:000000982081",
        "OriginalVersion": {
            "Base64Data": "JVBERi0xLjcgCiXi48/TIAoxIDAgb2JqIAo8PCAKL1R5cG(base64 PDF)",
        },
        "Signs": [
            {
                "Loginname": "lisxn",
                "Username": "LabconnTest",
                "SignerId": 770,
                "SerialNumber": "11111111",
                "IsSigned": null,
                "SignTime": null,
                "NumOrder": 1
            },
            {
                "Loginname": "ngancnk-kn",
                "Username": "Châu Nguyễn Khánh Ngân",
                "SignerId": 1081,
                "SerialNumber": null,
                "IsSigned": null,
                "SignTime": null,
                "NumOrder": 2
            }
        ]
    }
}
```
*Response from API*

```json
{
    "Data": {
        "Description": null,
        "IsFinishSign": false,
        "RoomCode": null,
        "RoomTypeCode": null,
        "WorkingDepartmentName": null,
        "PointSign": {
            "CoorXRectangle": 480.0,
            "CoorYRectangle": 522.0,
            "PageNumber": 1,
            "MaxPageNumber": 1,
            "WidthRectangle": null,
            "HeightRectangle": null,
            "TextPosition": 0,
            "TypeDisplay": 4,
            "SizeFont": null,
            "FormatRectangleText": null,
            "IsDisplaySignature": null,
            "Alignment": null,
            "IsBold": null,
            "IsItalic": null,
            "IsUnderlined": null,
            "FontName": null
        },
        "IsSignElectronic": false,
        "IsSigning": null,
        "DocumentCode": "000001237547",
        "DocumentName": "Phiếu kết quả thường qui",
        "DocumentId": 1237528,
        "TreatmentCode": "000000110967",
        "DocumentTypeId": 22,
        "DocumentGroupId": null,
        "HisCode": "TREATMENT_CODE:000000110967 SERVICE_REQ_CODE:000000982081",
        "IsCapture": false,
        "OriginalVersion": {
            "DocumentCode": null,
            "Url": null,
            "Base64Data": "JVBERi0xLjcgCiXi48/TIAoxIDAgb2JqIAo8PCAKL.... (base64 PDF)",
            "UrlXml": null,
            "Base64DataXml": null,
            "UrlJson": null,
            "Base64DataJson": null
        },
        "Base64Header": null,
        "MergeCode": null,
        "OriginalHigh": null,
        "IsSignParallel": null,
        "DocumentTime": null,
        "Signs": [
            {
                "DocumentCode": null,
                "NumOrder": 1,
                "Loginname": "huongdtm-xn",
                "Username": "Đinh Thị Mai Hương",
                "SignTime": null,
                "SignerId": 770,
                "DepartmentCode": null,
                "DepartmentName": null,
                "Title": null,
                "PatientCode": null,
                "FirstName": null,
                "LastName": null,
                "FullName": null,
                "SerialNumber": "042178001971",
                "CardCode": null,
                "CmndNumber": null,
                "ServiceCode": null,
                "RelationPeopleName": null,
                "RelationName": null,
                "RelationId": null,
                "FlowId": null,
                "RoomCode": null,
                "RoomName": null,
                "RoomTypeCode": null,
                "Version": {
                    "DocumentCode": "000001237547",
                    "Url": "\\Upload\\EMR\\000000110967\\54246c7d-7396-4ba5-adad-818e057ab545.pdf",
                    "Base64Data": "JVBERi0xLjcgCiXi48/TIAoxIDAgb2JqIAo8PCAKL1R5cGUgL0NhdGFsb2cgCi9QYWdlcyAy....(base64 PDF)",
                    "UrlXml": null,
                    "Base64DataXml": null,
                    "UrlJson": null,
                    "Base64DataJson": null
                },
                "LinkCode": null,
                "IsSigned": false,
                "Description": null,
                "UnSigners": null,
                "SignedImageData": null
            },
            {
                "DocumentCode": null,
                "NumOrder": 2,
                "Loginname": "ngancnk-kn",
                "Username": "Châu Nguyễn Khánh Ngân",
                "SignTime": null,
                "SignerId": 1081,
                "DepartmentCode": null,
                "DepartmentName": null,
                "Title": null,
                "PatientCode": null,
                "FirstName": null,
                "LastName": null,
                "FullName": null,
                "SerialNumber": null,
                "CardCode": null,
                "CmndNumber": null,
                "ServiceCode": null,
                "RelationPeopleName": null,
                "RelationName": null,
                "RelationId": null,
                "FlowId": null,
                "RoomCode": null,
                "RoomName": null,
                "RoomTypeCode": null,
                "Version": null,
                "LinkCode": null,
                "IsSigned": false,
                "Description": null,
                "UnSigners": null,
                "SignedImageData": null
            }
        ],
        "Loginname": null,
        "HisOrder": null,
        "BusinessCode": null,
        "DependentCode": null,
        "ParentDependentCode": null,
        "AttachmentCount": null,
        "DepartmentCode": null,
        "PaperName": null,
        "RawKind": null,
        "Width": null,
        "Height": null,
        "IsOutsideTreatment": false,
        "MediOrgCode": null,
        "FileType": 0
    },
    "Success": true,
    "Param": {
        "Messages": [],
        "BugCodes": [],
        "MessageCodes": [],
        "Start": null,
        "Limit": null,
        "Count": null,
        "ModuleCode": null,
        "LanguageCode": null,
        "Now": 0,
        "HasException": false
    }
}
```
*Lưu Ý*
```json
Các thông tin bắt buộc trả về cho LIS:
  DocumentId : trả về ID của đợt ký để LIS gọi API lấy PDF từ HIS. trường hợp HIS Ký lại thì vẫn giữ ID này để LIS lúc nào cũng lấy file PDF mới nhất về xem.
  Signs[0].Version
    Url : Đường dẫn lưu trên HIS
    Base64Data : Base64 đã được ký số
    
```


## 4. Xem PDF đã ký từ URL his trả về
- Endpoint: [http://api-url/Upload/EMR/000000110967/54246c7d-7396-4ba5-adad-818e057ab545.pdf](http://api-url/Upload/EMR/000000110967/54246c7d-7396-4ba5-adad-818e057ab545.pdf)
- Method: GET
- Header:
    Authorization: Bearer TokenCode

**Header example**
*Header*
```
Authorization:Bearer eyJhbGciOiJBMTI4Q0JDLUhTMjU2IiwidHlwIjoiSldUIiwia2lkIjoicW8zRTlISVE1SWh0N2U4dktoRzJtc1hhNHJNVUFrTUQifQ.eyJ1c2VybmFtZSI6InBob25nY2hhdWxhYl9hcGkiLCJyb2xlIjoiYWRtaW4iLCJuYmYiOjE3MDU0ODg4MTMsImV4cCI6MTcwNTQ5MjQxMywiaXNzIjoicGhvbmdjaGF1bGFiX2FwaSIsImF1ZCI6ImFwaSJ9.emskgyawz3TLaCuJxhytw0hC3UGd0HV7qz34QYSwW_c
```
*Ressonse data pdf*
```
HIS trả về byte[] PDF xem trực tiếp để LIS get về
```

## 5. Xem PDF mới nhất từ HIS trường hợp API mục 4 không tồn tại
- Endpoint: [http://api-url/api/EmrDocument/Get?param=ew0KICAgICJBcGlEYXRhIjogew0KICAgICAgICAiSUQiOiAxMjM3NTI4DQogICAgfQ0KfQ==](http://api-url/api/EmrDocument/Get?param=ew0KICAgICJBcGlEYXRhIjogew0KICAgICAgICAiSUQiOiAxMjM3NTI4DQogICAgfQ0KfQ==)
- Method: GET
- Header:
    Authorization: Bearer TokenCode
- Param: truyền vào base64
```
base64: với ID từ API Trình ký trả về ví dụ DocumentId: 1237528
{
    "ApiData": {
        "ID": 1237528
    }
}
```
  
**Header example**
*Header*
```
Authorization:Bearer eyJhbGciOiJBMTI4Q0JDLUhTMjU2IiwidHlwIjoiSldUIiwia2lkIjoicW8zRTlISVE1SWh0N2U4dktoRzJtc1hhNHJNVUFrTUQifQ.eyJ1c2VybmFtZSI6InBob25nY2hhdWxhYl9hcGkiLCJyb2xlIjoiYWRtaW4iLCJuYmYiOjE3MDU0ODg4MTMsImV4cCI6MTcwNTQ5MjQxMywiaXNzIjoicGhvbmdjaGF1bGFiX2FwaSIsImF1ZCI6ImFwaSJ9.emskgyawz3TLaCuJxhytw0hC3UGd0HV7qz34QYSwW_c
```
**Response example**
```json
{
    "Data": [
        {
            "ID": 395799,
            "CREATE_TIME": 20251218141229,
            "MODIFY_TIME": 20251218141230,
            "CREATOR": "huongdtm-xn",
            "MODIFIER": "huongdtm-xn",
            "APP_CREATOR": "EMR",
            "APP_MODIFIER": "EMR_VERSION_3",
            "IS_ACTIVE": 1,
            "IS_DELETE": 0,
            "GROUP_CODE": null,
            "DOCUMENT_CODE": "000000395780",
            "DOCUMENT_NAME": "Phiếu kết quả thường qui",
            "TREATMENT_CODE": "000000109971",
            "TREATMENT_ID": 111270,
            "DOCUMENT_TYPE_ID": 22,
            "HIS_CODE": "TREATMENT_CODE:000000109971 SERVICE_REQ_CODE:000000987461",
            "IS_MULTI_SIGN": null,
            "IS_CAPTURE": null,
            "REQUEST_LOGINNAME": "huongdtm-xn",
            "REQUEST_USERNAME": "Đinh Thị Mai Hương",
            "HEADER_URL": null,
            "MERGE_CODE": null,
            "ORIGINAL_HIGH": null,
            "COUNT_RESIGN_WAIT": null,
            "COUNT_RESIGN_FAILED": null,
            "COUNT_RESIGN_SUCCESS": null,
            "IS_SIGN_PARALLEL": null,
            "REJECTER": null,
            "NEXT_SIGNER": "thuydtl",
            "NEXT_FLOW_ID": null,
            "NEXT_ROOM": null,
            "SIGNERS": "huongdtm-xn",
            "UN_SIGNERS": "thuydtl",
            "CREATE_DATE": 20251218000000,
            "DOCUMENT_NAME_UNSIGN": "Phieu ket qua thuong qui",
            "DOCUMENT_TIME": null,
            "DOCUMENT_DATE": null,
            "DOCUMENT_GROUP_ID": null,
            "ATTACHMENT_COUNT": null,
            "MAIN_DOCUMENT_ID": null,
            "HAS_SUB_DOCUMENT": null,
            "DEPENDENT_CODE": null,
            "PARENT_DEPENDENT_CODE": null,
            "HIS_ORDER": null,
            "PAPER_NAME": null,
            "RAW_KIND": null,
            "WIDTH": null,
            "HEIGHT": null,
            "IS_PATIENT_ISSUED": null,
            "LAST_VERSION_URL": "\\Upload\\EMR\\000000109971\\2964af7b-5dd3-4e1d-8f3d-2ae813d79d74.pdf",
            "REJECT_TIME": null,
            "REJECT_DATE": null,
            "REJECT_REASON": null,
            "VIR_CREATE_MONTH": 20251200000000.0,
            "VIR_CREATE_YEAR": 20250000000000.0,
            "CANCEL_REASON": null,
            "CANCEL_LOGINNAME": null,
            "CANCEL_USERNAME": null,
            "DOCUMENT_FILE_TYPE": "PDF",
            "LAST_JSON_VERSION_URL": null,
            "LAST_XML_VERSION_URL": null,
            "APPROVAL_SIGNER_ID": null,
            "CANCELER": null,
            "DEPARTMENT_CODE": "KTN",
            "IS_OUTSIDE_TREATMENT": null,
            "MEDI_ORG_CODE": null,
            "DOCUMENT_CLOUD_ID": null,
            "EMR_ATTACHMENT": [],
            "EMR_DOCUMENT_CONTENT": [],
            "EMR_TREATMENT": null,
            "EMR_DOCUMENT_TYPE": null,
            "EMR_DOCUMENT_GROUP": null,
            "EMR_DOCUMENT1": [],
            "EMR_DOCUMENT2": null,
            "EMR_OFFLINE_SIGN": [],
            "EMR_SIGN": [],
            "EMR_VERSION": []
        }
    ],
    "Success": true,
    "Param": {
        "Messages": null,
        "BugCodes": null,
        "MessageCodes": [],
        "Start": 0,
        "Limit": 9999,
        "Count": 1,
        "ModuleCode": null,
        "LanguageCode": null,
        "Now": 0,
        "HasException": false
    }
}
```
*Ghi chú*
```
LAST_VERSION_URL : URL Mới từ HIS để gọi API mục 4 lấy PDF
```



## 6. Hủy trình ký PDF đã ký
- Endpoint: [http://api-url/api/EmrDocument/Delete](http://api-url/api/EmrDocument/Delete)
- Method: POST
- Header:
    Authorization: Bearer TokenCode
  
**Header example**
*Header*
```
Authorization:Bearer eyJhbGciOiJBMTI4Q0JDLUhTMjU2IiwidHlwIjoiSldUIiwia2lkIjoicW8zRTlISVE1SWh0N2U4dktoRzJtc1hhNHJNVUFrTUQifQ.eyJ1c2VybmFtZSI6InBob25nY2hhdWxhYl9hcGkiLCJyb2xlIjoiYWRtaW4iLCJuYmYiOjE3MDU0ODg4MTMsImV4cCI6MTcwNTQ5MjQxMywiaXNzIjoicGhvbmdjaGF1bGFiX2FwaSIsImF1ZCI6ImFwaSJ9.emskgyawz3TLaCuJxhytw0hC3UGd0HV7qz34QYSwW_c
```

*Body*
```
base4: với ID từ API Trình ký trả về ví dụ DocumentId: 1237528
{
    "ApiData": 1237528
}
```

**Response example Success**
```json
{
    "Data": false,
    "Success": true,
    "Param": null
}
```

**Response example Error**
```json
{
    "Data": false,
    "Success": false,
    "Param": {
        "Messages": [
            "Hồ sơ bệnh án đã được lưu trữ"
        ],
        "BugCodes": [],
        "MessageCodes": [],
        "Start": null,
        "Limit": null,
        "Count": null,
        "ModuleCode": null,
        "LanguageCode": null,
        "Now": 0,
        "HasException": false
    }
}
```

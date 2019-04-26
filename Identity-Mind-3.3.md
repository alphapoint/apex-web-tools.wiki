Here is an example config for the new Identity Mind workflow

```javascript
  "KYC": {
    "UpfrontKYC": true,
    "MinimumVerificationLevel": 1,
    "type": "IM3.2",
    "requestIdentifier": "",
    "levels": [
      {
        "level": 1,
        "label": "Level 1",
        "description": {
          "benefits": [],
          "requirements": "Verify personal information. No uploads."
        },
        "verifiedMessage": "Verified for Level 1",
        "underReviewMessage": "Application under review. Check back later.",
        "steps": [
          {
            "nextPageLabel": "Continue to ID verification",
            "sections": [
              {
                "label": "Personal Information",
                "form": [
                  {
                    "label": "First Name",
                    "name": "firstName",
                    "validators": []
                  },
                  {
                    "label": "Middle Name",
                    "name": "middleName",
                    "validators": []
                  },
                  {
                    "label": "Last Name",
                    "name": "lastName",
                    "validators": []
                  },
                  {
                    "label": "Date of Birth",
                    "name": "dob",
                    "validators": []
                  }
                ]
              },
              {
                "label": "Billing Information",
                "form": [
                  {
                    "label": "Billing Phone",
                    "name": "phone",
                    "validators": []
                  },
                  {
                    "label": "Billing Country",
                    "name": "billingCountry",
                    "validators": []
                  },
                  {
                    "label": "Billing Street Address",
                    "name": "billingStreetAddress",
                    "info": "(100 Washington Way)",
                    "validators": []
                  },
                  {
                    "label": "Billing State",
                    "name": "state",
                    "info": "Abbreviation only",
                    "validators": []
                  },
                  {
                    "label": "Billing City",
                    "name": "billingCity",
                    "validators": []
                  },
                  {
                    "label": "Billing Zip",
                    "name": "billingZip",
                    "type": "text",
                    "validators": []
                  }
                ]
              }
            ]
          },
          {
            "prevPageLabel": "Go Back",
            "nextPageLabel": "Upload your ID",
            "sections": [
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "Type of ID you want to upload",
                    "name": "DocumentType",
                    "validators": []
                  },
                  {
                    "label": "Document Country",
                    "name": "DocumentCountry",
                    "validators": []
                  },
                  {
                    "label": "Document State",
                    "name": "DocumentState",
                    "validators": []
                  }
                ]
              }
            ]
          },
          {
            "prevPageLabel": "Go Back",
            "nextPageLabel": "Last step",
            "sections": [
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "",
                    "name": "scandata",
                    "validators": []
                  },
                  {
                    "label": "Image of the back of your Drivers License",
                    "name": "backsideimagedata",
                    "type": "country",
                    "validators": ["required"]
                  },
                  {
                    "placeholder": "Upload selfie",
                    "name": "faceimages"
                  }
                ]
              }
            ]
          },
          {
            "prevPageLabel": "Go Back",
            "nextPageLabel": "Confirm and Submit",
            "sections": [
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "Nationality",
                    "name": "memo1",
                    "type": "text",
                    "validators": ["required"]
                  },
                  {
                    "label": "Country of Birth",
                    "name": "memo2",
                    "type": "country",
                    "validators": ["required"]
                  },
                  {
                    "label": "Tax ID",
                    "name": "memo3",
                    "type": "text",
                    "validators": ["required"]
                  },
                  {
                    "label": "Tax Country",
                    "name": "memo4",
                    "type": "country",
                    "validators": ["required"]
                  },
                  {
                    "label": "Sources of Funds",
                    "name": "memo5",
                    "type": "text",
                    "validators": ["required"]
                  },
                  {
                    "label": "Sources of Wealth",
                    "name": "memo6",
                    "type": "text",
                    "validators": ["required"]
                  }
                ]
              },
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "Proof of address",
                    "name": "memo7",
                    "type": "upload",
                    "validators": ["required"],
                    "maxSize": 3.8
                  },
                  {
                    "label": "Bank Statement",
                    "name": "memo8",
                    "type": "upload",
                    "validators": ["required"],
                    "maxSize": 3.8
                  },
                  {
                    "label": "Proof of Funds",
                    "name": "memo9",
                    "type": "upload",
                    "validators": ["required"],
                    "maxSize": 3.8
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        "level": 1,
        "label": "Level 1",
        "description": {
          "benefits": [],
          "requirements": "Verify personal information. No uploads."
        },
        "verifiedMessage": "Verified for Level 1",
        "underReviewMessage": "Application under review. Check back later.",
        "steps": [
          {
            "nextPageLabel": "Continue to ID verification",
            "sections": [
              {
                "label": "Personal Information",
                "form": [
                  {
                    "label": "First Name",
                    "name": "firstName",
                    "validators": []
                  },
                  {
                    "label": "Middle Name",
                    "name": "middleName",
                    "validators": []
                  },
                  {
                    "label": "Last Name",
                    "name": "lastName",
                    "validators": []
                  },
                  {
                    "label": "Date of Birth",
                    "name": "dob",
                    "validators": []
                  }
                ]
              },
              {
                "label": "Billing Information",
                "form": [
                  {
                    "label": "Billing Phone",
                    "name": "phone",
                    "validators": []
                  },
                  {
                    "label": "Billing Country",
                    "name": "billingCountry",
                    "validators": []
                  },
                  {
                    "label": "Billing Street Address",
                    "name": "billingStreetAddress",
                    "info": "(100 Washington Way)",
                    "validators": []
                  },
                  {
                    "label": "Billing State",
                    "name": "state",
                    "info": "Abbreviation only",
                    "validators": []
                  },
                  {
                    "label": "Billing City",
                    "name": "billingCity",
                    "validators": []
                  },
                  {
                    "label": "Billing Zip",
                    "name": "billingZip",
                    "type": "text",
                    "validators": []
                  }
                ]
              }
            ]
          },
          {
            "prevPageLabel": "Go Back",
            "nextPageLabel": "Upload your ID",
            "sections": [
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "Type of ID you want to upload",
                    "name": "DocumentType",
                    "validators": []
                  },
                  {
                    "label": "Document Country",
                    "name": "DocumentCountry",
                    "validators": []
                  },
                  {
                    "label": "Document State",
                    "name": "DocumentState",
                    "validators": []
                  }
                ]
              }
            ]
          },
          {
            "prevPageLabel": "Go Back",
            "nextPageLabel": "Last step",
            "sections": [
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "",
                    "name": "scandata",
                    "validators": []
                  },
                  {
                    "label": "Image of the back of your Drivers License",
                    "name": "backsideimagedata",
                    "type": "country",
                    "validators": ["required"]
                  },
                  {
                    "placeholder": "Upload selfie",
                    "name": "faceimages"
                  }
                ]
              }
            ]
          },
          {
            "prevPageLabel": "Go Back",
            "nextPageLabel": "Confirm and Submit",
            "sections": [
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "Nationality",
                    "name": "memo1",
                    "type": "text",
                    "validators": ["required"]
                  },
                  {
                    "label": "Country of Birth",
                    "name": "memo2",
                    "type": "country",
                    "validators": ["required"]
                  },
                  {
                    "label": "Tax ID",
                    "name": "memo3",
                    "type": "text",
                    "validators": ["required"]
                  },
                  {
                    "label": "Tax Country",
                    "name": "memo4",
                    "type": "country",
                    "validators": ["required"]
                  },
                  {
                    "label": "Sources of Funds",
                    "name": "memo5",
                    "type": "text",
                    "validators": ["required"]
                  },
                  {
                    "label": "Sources of Wealth",
                    "name": "memo6",
                    "type": "text",
                    "validators": ["required"]
                  }
                ]
              },
              {
                "label": "ID Verification",
                "form": [
                  {
                    "label": "Proof of address",
                    "name": "memo7",
                    "type": "upload",
                    "validators": ["required"],
                    "maxSize": 3.8
                  },
                  {
                    "label": "Bank Statement",
                    "name": "memo8",
                    "type": "upload",
                    "validators": ["required"],
                    "maxSize": 3.8
                  },
                  {
                    "label": "Proof of Funds",
                    "name": "memo9",
                    "type": "upload",
                    "validators": ["required"],
                    "maxSize": 3.8
                  }
                ]
              }
            ]
          }
        ]
      }
    ],
    "highlightStyle": "star"
  }
```
<!DOCTYPE html>
<html>

<head>
    <title>State & District Dropdown - India</title>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>

<body>
    <h2>Select State and District</h2>
    <label for="state">State:</label>
    <select id="state">
        <option value="">Select State</option>
    </select>
    <br><br>
    <label for="district">District:</label>
    <select id="district">
        <option value="">Select District</option>
    </select>
    <script>
        $(document).ready(function () {
            $.getJSON("states.json", function (response) {
                let states = response.states;
                $.each(states, function (index, state) {
                    $('#state').append(
                        $('<option>', {
                            value: state.state_name,
                            text: state.state_name
                        })
                    );
                });
            });
        });
        // Load districts based on selected state
        $('#state').on('change', function () {
            let stateId = $(this).val();
            console.log("Selected State ID:", stateId);
            $('#district').html('<option value="">Select District</option>');
            if (stateId) {
                $.getJSON('districts.json', function (data) {
                    let response = data[stateId]; // Get data by stateId
                    if (response && response.districts) {
                        $.each(response.districts, function (index, district) {
                            $('#district').append(
                                $('<option>', {
                                    value: district.district_id,
                                    text: district.district_name
                                })
                            );
                        });
                    }
                });
            }
        });
    </script>
</body>

</html>



{
  "states": [
    {
      "state_id": 1,
      "state_name": "Andaman and Nicobar Islands"
    },
    {
      "state_id": 2,
      "state_name": "Andhra Pradesh"
    },
    {
      "state_id": 3,
      "state_name": "Arunachal Pradesh"
    },
    {
      "state_id": 4,
      "state_name": "Assam"
    },
    {
      "state_id": 5,
      "state_name": "Bihar"
    },
    {
      "state_id": 6,
      "state_name": "Chandigarh"
    },
    {
      "state_id": 7,
      "state_name": "Chhattisgarh"
    },
    {
      "state_id": 8,
      "state_name": "Dadra and Nagar Haveli"
    },
    {
      "state_id": 9,
      "state_name": "Delhi"
    },
    {
      "state_id": 10,
      "state_name": "Goa"
    },
    {
      "state_id": 11,
      "state_name": "Gujarat"
    },
    {
      "state_id": 12,
      "state_name": "Haryana"
    },
    {
      "state_id": 13,
      "state_name": "Himachal Pradesh"
    },
    {
      "state_id": 14,
      "state_name": "Jammu and Kashmir"
    },
    {
      "state_id": 15,
      "state_name": "Jharkhand"
    },
    {
      "state_id": 16,
      "state_name": "Karnataka"
    },
    {
      "state_id": 17,
      "state_name": "Kerala"
    },
    {
      "state_id": 18,
      "state_name": "Ladakh"
    },
    {
      "state_id": 19,
      "state_name": "Lakshadweep"
    },
    {
      "state_id": 20,
      "state_name": "Madhya Pradesh"
    },
    {
      "state_id": 21,
      "state_name": "Maharashtra"
    },
    {
      "state_id": 22,
      "state_name": "Manipur"
    },
    {
      "state_id": 23,
      "state_name": "Meghalaya"
    },
    {
      "state_id": 24,
      "state_name": "Mizoram"
    },
    {
      "state_id": 25,
      "state_name": "Nagaland"
    },
    {
      "state_id": 26,
      "state_name": "Odisha"
    },
    {
      "state_id": 27,
      "state_name": "Puducherry"
    },
    {
      "state_id": 28,
      "state_name": "Punjab"
    },
    {
      "state_id": 29,
      "state_name": "Rajasthan"
    },
    {
      "state_id": 30,
      "state_name": "Sikkim"
    },
    {
      "state_id": 31,
      "state_name": "Tamil Nadu"
    },
    {
      "state_id": 32,
      "state_name": "Telangana"
    },
    {
      "state_id": 33,
      "state_name": "Tripura"
    },
    {
      "state_id": 34,
      "state_name": "Uttar Pradesh"
    },
    {
      "state_id": 35,
      "state_name": "Uttarakhand"
    },
    {
      "state_id": 36,
      "state_name": "West Bengal"
    },
    {
      "state_id": 37,
      "state_name": "Daman and Diu"
    }
  ],
  "ttl": 37
}
District:
{
  "1": {
    "districts": [
      { "district_id": 3, "district_name": "Nicobar" },
      { "district_id": 1, "district_name": "North and Middle Andaman" },
      { "district_id": 2, "district_name": "South Andaman" }
    ],
    "ttl": 24
  },
  "2": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "3": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "4": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "5": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "6": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "7": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "8": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "9": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "10": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "11": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "12": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "13": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "14": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "15": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "16": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "17": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "18": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "19": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "20": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "21": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "22": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "23": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "24": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "25": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "26": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "27": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "28": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "29": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "30": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "31": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "32": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "33": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "34": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "35": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "36": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  },
  "37": {
    "districts": [
      { "district_id": 138, "district_name": "Daman" },
      { "district_id": 139, "district_name": "Diu" }
    ],
    "ttl": 24
  }
  
}

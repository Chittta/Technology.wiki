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
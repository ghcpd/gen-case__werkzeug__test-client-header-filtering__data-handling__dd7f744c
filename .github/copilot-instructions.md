# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_formparser.py::TestFormParser::test_limiting tests/test_formparser.py::TestFormParser::test_urlencoded_no_max tests/test_http.py::TestHTTPUtility::test_authorization_basic_incorrect_padding tests/test_http.py::TestHTTPUtility::test_authorization_header tests/test_http.py::TestHTTPUtility::test_bad_authorization_header_encoding tests/test_http.py::TestHTTPUtility::test_www_authenticate_header tests/test_http.py::TestRange::test_content_range_parsing tests/test_http.py::TestRange::test_range_parsing tests/test_http.py::test_content_range_invalid_int[*/\U0001fbf1\U0001fbf2\U0001fbf3] tests/test_http.py::test_content_range_invalid_int[1-+2/3] tests/test_http.py::test_content_range_invalid_int[1_23-125/*] tests/test_http.py::test_range_invalid_int[+1-] tests/test_http.py::test_range_invalid_int[1-1_23] tests/test_http.py::test_range_invalid_int[\U0001fbf1\U0001fbf2\U0001fbf3] tests/test_test.py::test_envrion_builder_multiple_headers -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.

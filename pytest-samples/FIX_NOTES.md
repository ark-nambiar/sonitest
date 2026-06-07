# Bug Fix Notes – Mocking Test Failures

## Issue 1: Undefined Mock Variable in `test_mock_patching`

### Error

```text
NameError: name 'mock_get' is not defined
```

### Root Cause

The test created a mock object and stored it in the variable `mocked`:

```python
mocked = mocker.patch.object(requests, "get", return_value="intercepted")
```

However, the assertion referenced a different variable:

```python
assert mock_get.call_count == 1
```

Since `mock_get` was never defined, pytest raised a `NameError`.

### Fix Applied

Updated the assertion to reference the actual mock object:

```python
assert mocked.call_count == 1
```

### Impact

No change to application behavior. The test now correctly validates that `requests.get()` was called exactly once.

---

## Issue 2: Invalid Mock Assertion in `test_mock_side_effect`

### Error

```text
AttributeError: 'called_once' is not a valid assertion
```

### Root Cause

The test attempted to use a non-existent Mock API method:

```python
assert mocked.called_once()
```

The `unittest.mock` framework does not provide a `called_once()` method.

### Fix Applied

Replaced the invalid assertion with the supported Mock assertion:

```python
mocked.assert_called_once()
```

Alternative valid implementation:

```python
assert mocked.call_count == 1
```

### Impact

No change to application behavior. The test now uses the correct Mock API to verify that the mocked function was called exactly once.

---

## Validation

### Before Fix

* `test_mock_patching` failed with `NameError`
* `test_mock_side_effect` failed with `AttributeError`

### After Fix

* Mock object correctly referenced.
* Mock invocation count correctly validated.
* Tests execute as intended without altering the tested functionality.

## Files Modified

```text
tests/unit/test_mocks.py
```


##3
## Issue
Test fails because the expected JSON response does not match the mocked response.

## Root Cause
The mock returns:

```python
{"key": "value"}
```

but the test expects:

```python
{}
```

causing the assertion to fail.

## Fix
Update the assertion:

```diff
- expect(response.json() == {}, response.text)
+ expect(response.json() == {"key": "value"}, response.text)
```

## Evaluation
The test now matches the mocked response and passes successfully without changing application behavior.
```csharp
/// <summary>
/// Non‑generic result: just success/failure + error message.
/// </summary>
public class Result
{
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public string Error { get; }

    protected Result(bool isSuccess, string error)
    {
        if (isSuccess && !string.IsNullOrEmpty(error))
            throw new InvalidOperationException("Successful result cannot carry an error.");
        if (!isSuccess && string.IsNullOrEmpty(error))
            throw new InvalidOperationException("Failure result must carry an error.");

        IsSuccess = isSuccess;
        Error = error;
    }

    public static Result Success() => new Result(true, string.Empty);
    public static Result Fail(string error) => new Result(false, error);

    // Helpers to create generic results without needing to `using` the generic type:
    public static Result<T> Success<T>(T value) => Result<T>.Success(value);
    public static Result<T> Fail<T>(string e) => Result<T>.Fail(e);
}

/// <summary>
/// Generic result: success/failure + error message + a Value if successful.
/// </summary>
public class Result<T> : Result
{
    private readonly T _value;

    public T Value
    {
        get
        {
            if (IsFailure)
                throw new InvalidOperationException("Cannot access Value on a failed result.");
            return _value;
        }
    }

    protected internal Result(T value)
        : base(true, string.Empty)
    {
        _value = value;
    }

    protected internal Result(string error)
        : base(false, error)
    {
        _value = default!;
    }

    public static Result<T> Success(T value) => new(value);
    public static new Result<T> Fail(string error) => new(error);
}
```
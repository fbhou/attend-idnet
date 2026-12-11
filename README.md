# ID reader .NET example: staff attendance check

Here is a ID reader .NET project in C# that handles this case. Clocks staff in and out with a face check that cannot be faked with a photo.

Terminal captures, liveness runs, and the match decides whether the punch is recorded.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Feel free to copy any of this into your own project.

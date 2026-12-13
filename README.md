# Handmade Hero - Offline Viewer

## Setup

Put your MP4s in `video_data/` and the optional timestamp files in
`timestamps_data/`. Keep both folders beside `index.html` and open it in a
browser. No installation or server is needed.

```text
index.html
video_data/Handmade Hero Day 001 - Setting Up the Windows Build (1080p_30fps_H264-128kbit_AAC).mp4
timestamps_data/Handmade Hero Day 001 - Setting Up the Windows Build (1080p_30fps_H264-128kbit_AAC).html
```

The viewer expects the filenames JDownloader used when downloading these
videos from YouTube. Use three digits for the day and match the title,
spaces and format exactly.
The `chapters-data` list in `index.html` specifies exceptions with `videoTitle`,
`videoFormat` and `timestampTitle`. For Day 001 Q&A, the video title is `Q&A`
and the timestamp title is `Setting Up the Windows Build - Q&A`.

## Extract timestamps

Skip this if the episode already has a timestamp file.

1. Create a browser bookmark named **HH Timestamps**. Paste the entire code
   below, including `javascript:`, into the bookmark's URL field.
2. Open an episode on the [Handmade Hero guide](https://guide.handmadehero.org/code/day051/)
   and click **HH Timestamps**.
3. Move the downloaded `.html` file into `timestamps_data/`. Check the filename
   against `index.html`, then reopen the episode in the offline viewer.

<details>
<summary>Show bookmark code</summary>

```javascript
javascript:(function SaveTimestamps()
{
    const Day = location.pathname.match(/day(\d{1,3})/i);
    const Title = document.querySelector(".episode_name");
    const Markers = document.querySelectorAll(".markers .marker[data-timestamp]");
    if(location.hostname !== "guide.handmadehero.org" || !Day || !Title || !Markers.length)
    {
        alert("Open an episode on the Handmade Hero guide first.");
        return;
    }

    const Chapters = [];
    for(let Index = 0; Index < Markers.length; ++Index)
    {
        const Marker = Markers[Index];
        const Start = Number(Marker.getAttribute("data-timestamp"));
        const Content = Marker.querySelector(".cineraContent");
        if(!Content || !Number.isFinite(Start))
        {
            continue;
        }

        const Copy = Content.cloneNode(true);
        const Time = Copy.querySelector(".timecode");
        if(Time)
        {
            Time.remove();
        }

        const Label = Copy.textContent.trim();
        if(Label)
        {
            Chapters.push({ start: Math.round(Start), label: Label });
        }
    }

    if(!Chapters.length)
    {
        alert("No timestamps found.");
        return;
    }

    function HandleTimestampQuery(Event)
    {
        if(!Event.data || Event.data.type !== "timestamps-query" || !Event.source)
        {
            return;
        }

        const Response = { type: "timestamps-response", chapters: CHAPTERS };
        Event.source.postMessage(Response, "*");
    }

    const Data = JSON.stringify(Chapters, null, 4).replace(/</g, "\\u003c");
    let Page = '<!doctype html>\n<meta charset="utf-8">\n<script>\n';
    Page += "const CHAPTERS = " + Data + ";\n";
    Page += HandleTimestampQuery.toString() + "\n";
    Page += 'window.addEventListener("message", HandleTimestampQuery);\n</script>';

    const NumberText = Day[1].padStart(3, "0");
    const Name = Title.textContent.trim().replace(/[\\/:*?"<>|]/g, "_");
    const File = new Blob([Page], { type: "text/html;charset=utf-8" });
    const Link = document.createElement("a");
    Link.href = URL.createObjectURL(File);
    Link.download = "Handmade Hero Day " + NumberText + " - " + Name + " (1080p_30fps_H264-128kbit_AAC).html";
    document.body.appendChild(Link);
    Link.click();
    Link.remove();

    function ReleaseFile()
    {
        URL.revokeObjectURL(Link.href);
    }

    setTimeout(ReleaseFile, 1000);
})();
```

</details>

## Watching

Search by day or title. **Previous** and **Next** include the separate Q&A
videos.

| Keys | Action |
| --- | --- |
| Space or K | Play or pause |
| ← / → | Back or forward 5 seconds |
| J / L | Back or forward 10 seconds |
| Shift + ← / → | Previous or next timestamp |
| , / . | Previous or next frame while paused |
| ↓ / ↑ | Adjust volume by 5% |
| Shift + ↓ / ↑ | Adjust speed by 0.25x |
| M / F | Toggle mute / fullscreen |

## Progress

Choose **Continue**, then press Play to resume. Progress is saved in this
browser profile. The trash button permanently clears viewing history and
saved positions for all episodes and Q&As after confirmation.

<script>
    import image from '$lib/assets/bg.png';
</script>

<main class="bg-[#0e0b0b] h-screen p-20">
    <div class="flex gap-10 h-full">

        <!-- LEFT SIDE (text) -->
        <div class="flex-1 text-white">
            <p class="text-xl">this is <b>vinculum</b></p>

            <p class="mt-2 text-white">
                vinculum is a software company
                <a class="underline align-sub text-sm text-gray-600" href="/"
                   onclick={() => alert("its just a dev pushing his finished projects to the web :P")}>(?)</a>
                that makes open source software,
                <span class="text-gray-500">(and soon hardware?)</span>
                for the better.
                <br />
                visit our github at
                <a class="underline text-gray-300" href="https://github.com/vinculum-official" target="_blank">
                    https://github.com/vinculum-official
                </a>
                <br /><br />
                we &lt;3 opensource.
                <a class="underline align-sub text-sm text-gray-600" href="/"
                   onclick={() => alert("we at vinculum promise to prioritize humans over everything else, refrain from AI overuse, and always create projects that empower people.")}>(?)</a>
            </p>

            <br /><br />

            <p>our projects:</p>
            <ul class="list-disc list-inside text-gray-300">
                <li><a class="underline" href="https://cairn.vncl.xyz">cairn - notes app</a></li>
                <li><a class="underline" href="https://chatrooms.vncl.xyz">chatrooms - make private chatrooms</a></li>
                <li><a class="underline" href="https://kontentklear.vncl.xyz">kontentklear - remove backgrounds from images, on-device</a></li>
                <li><a class="underline" href="https://quicksave.vncl.xyz">quicksave - markdown notes, on device, downloadable as pdfs</a></li>
            </ul>
        </div>

        <!-- RIGHT SIDE (image fills whitespace) -->
        <div class="flex-1 flex items-center justify-center">
            <img
                src={image}
                alt="Background"
                class="max-w-full max-h-full object-contain"
            />
        </div>

    </div>
</main>

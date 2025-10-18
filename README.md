📂 Download Folder Sorter

This is a robust, self-contained Python utility designed to automatically organize files from a download or temporary directory into categorized folders on a specified external storage location. It includes critical safety checks and advanced deduplication logic to prevent data loss and storage clutter.

✨ Key FeaturesRobust Deduplication: Uses SHA256 hashing to compare file contents, ensuring identical files (even if renamed) are skipped, preventing unnecessary file copies.Safety Lock: Performs a critical filesystem check to confirm the source and target directories are on different devices. This prevents accidentally sorting files back onto the same main disk if the external drive is unmounted, avoiding drive fill-up and potential data loss.Version Conflict Handling: If a file with the same name but different content is encountered in the target, the script automatically renames and moves the new file with a sequential number (e.g., 

file_1.pdf).Categorized Sorting: Moves files into clearly defined subdirectories based on extension (Music, Video, Documents, etc.).Empty Directory Cleanup: Recursively removes empty folders from the source directory after files have been moved.Audio Feedback: Plays customizable .wav files for start, success, and fatal error notifications.⚙️ 

Configuration & PathsThe script is highly customizable through the Configuration Section at the top of the file.VariableDefault ValueDescriptionDEFAULT_DOWNLOAD_DIR~/DownloadsThe source folder to scan for files.DEFAULT_TARGET_DIR/run/media/carlos/nvme/MediaThe base target directory where category folders will be created
(e.g., /run/media/carlos/nvme/Media/Music).SOUNDS~/wav/...Paths to .wav files for START, SUCCESS, and ERROR notifications. Set to None to disable.FILE_TYPESDefined dictionaryDictionary mapping folder names (e.g., 'Music') 
to file extensions (e.g., ('.mp3', '.flac')).

Running the ScriptYou can execute the script manually or, more commonly, set it up as a cron job or systemd timer for automated scheduling.Bash# Run with default paths:
/home/carlos/.local/bin/sort.py

# OR override the source and target directories using arguments:
/home/carlos/.local/bin/sort.py --source /path/to/my/temp --target /path/to/archive

🚀 File CategoriesFiles are sorted into the following subdirectories under your DEFAULT_TARGET_DIR:

Category FolderExtensions Included

Music.mp3, .flacVideo.avi, .mkv, .webmPictures.jpg, .jpeg, .png, .gif, .mp4, .jfifDocuments.pdf, .doc, .docx, .txtScripts.py, .sh, .rb, .jsArchives.zip, .rar, .7z, .tar, etc.Soundfiles.wavISOimages.iso, .imgWin-programs.exe, .batOtherAll uncategorized files🪵 

LoggingThe script logs its activity, including moves, skips, renamed files, and any errors, to:/home/carlos/sort_log.log

The log file is automatically rotated, keeping a single backup file (.1) once the main file reaches 1MB.

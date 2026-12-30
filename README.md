# The Lost Tapes

All six source WAVs are included in Originals/SFX/. Track titles and filenames are listed in Tapes.wsources.

Open lost_tapes_Cassette.wproj in Wwise 2013.2.9 build 4872. Generate SoundBanks for Windows with LostTapes_radio_all selected. The standard Copy Streamed Files step exports numeric WEMs alongside the bank in GeneratedSoundBanks/Windows. Tapes.wsources also exports the six iDroid WEMs under Tapes.

The bank contains four looping Play_sfx_radio_ events for 09, 12, 13 and 15 and six Play_LostTapes_quiet_ events for Quiet. Tracks 06 and 14 are rewards. All ten sounds use streaming. Keep the matching world and Quiet sources on the same WAV and conversion settings.

Wwise generates a BNK and separate streams. The game's SBP requires a separate packaging step. Wwise exports ten numeric files because the playback objects have different IDs. The mod uses six distinct recordings. For each matching pair, verify identical audio and point both sources at the world recording's media ID. Preserve each event and its Play target. Use vanilla radio_all parents 0x036aa0db for world radios and 0x1fc02e28 for Quiet, excluding local monitoring mixers. Pack the bank and the six streams into LostTapes_radio_all.sbp using the TPP SBPL and STPL layout. Keep the game's Init bank.

The mod loads this shared bank through LostTapes_radio_all.fpk. LostTapes.lua controls collection, rewards and which songs appear in Quiet's menu.

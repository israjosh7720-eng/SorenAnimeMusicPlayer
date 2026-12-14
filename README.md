
package com.soren.music

import android.Manifest
import android.content.pm.PackageManager
import android.media.MediaPlayer
import android.os.Bundle
import android.provider.MediaStore
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView
import android.widget.Toast
import android.app.Activity

class MainActivity : Activity() {

    private var player: MediaPlayer? = null
    private var songs = mutableListOf<Pair<String, String>>()
    private var currentSong = -1
    private lateinit var songTitle: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val layout = LinearLayout(this)
        layout.orientation = LinearLayout.VERTICAL
        layout.setPadding(30, 50, 30, 30)
        layout.setBackgroundColor(0xFF101010.toInt())

        val title = TextView(this)
        title.text = "SØREN"
        title.textSize = 32f
        title.setTextColor(0xFFB52B48.toInt())
        layout.addView(title)

        songTitle = TextView(this)
        songTitle.text = "Selecciona una canción"
        songTitle.textSize = 18f
        songTitle.setTextColor(-1)
        layout.addView(songTitle)

        val play = Button(this)
        play.text = "▶  REPRODUCIR"
        play.setOnClickListener { playSong(currentSong) }
        layout.addView(play)

        val next = Button(this)
        next.text = "SIGUIENTE ⏭"
        next.setOnClickListener {
            if (songs.isNotEmpty()) {
                currentSong = (currentSong + 1) % songs.size
                playSong(currentSong)
            }
        }
        layout.addView(next)

        setContentView(layout)

        if (checkSelfPermission(Manifest.permission.READ_MEDIA_AUDIO)
            == PackageManager.PERMISSION_GRANTED) {
            loadSongs()
        } else {
            requestPermissions(
                arrayOf(Manifest.permission.READ_MEDIA_AUDIO), 100
            )
        }
    }

    private fun loadSongs() {
        songs.clear()
        val uri = MediaStore.Audio.Media.EXTERNAL_CONTENT_URI
        val cursor = contentResolver.query(uri, null, null, null, null)

        cursor?.use {
            val nameColumn = it.getColumnIndex(MediaStore.Audio.Media.TITLE)
            val pathColumn = it.getColumnIndex(MediaStore.Audio.Media.DATA)

            while (it.moveToNext()) {
                val name = it.getString(nameColumn)
                val path = it.getString(pathColumn)
                songs.add(Pair(name, path))

                val button = Button(this)
                button.text = name
                button.setOnClickListener {
                    currentSong = songs.indexOf(Pair(name, path))
                    playSong(currentSong)
                }
                (findViewById<LinearLayout>(android.R.id.content)
                    .getChildAt(0) as? LinearLayout)?.addView(button)
            }
        }
    }

    private fun playSong(index: Int) {
        if (index !in songs.indices) return

        player?.release()
        player = MediaPlayer()

        try {
            player?.setDataSource(songs[index].second)
            player?.prepare()
            player?.start()
            songTitle.text = songs[index].first
        } catch (e: Exception) {
            Toast.makeText(this, "No se pudo reproducir", Toast.LENGTH_SHORT).show()
        }
    }

    override fun onRequestPermissionsResult(
        requestCode: Int,
        permissions: Array<out String>,
        grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        if (requestCode == 100 && grantResults.isNotEmpty()
            && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            loadSongs()
        }
    }

    override fun onDestroy() {
        player?.release()
        super.onDestroy()
    }
}

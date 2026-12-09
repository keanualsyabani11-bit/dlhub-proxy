package com.jaccksallas.ortu.parent

import android.app.Activity
import android.os.Bundle
import android.text.InputType
import android.widget.Button
import android.widget.EditText
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.database.DataSnapshot
import com.google.firebase.database.DatabaseError
import com.google.firebase.database.FirebaseDatabase
import com.google.firebase.database.ValueEventListener

class ParentActivity : Activity() {

    private val db = FirebaseDatabase.getInstance().reference
    private val prefs by lazy { getSharedPreferences("parent", MODE_PRIVATE) }
    private lateinit var root: LinearLayout
    private var code = ""

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(40, 40, 40, 40)
        }
        setContentView(ScrollView(this).apply { addView(root) })
        FirebaseAuth.getInstance().signInAnonymously().addOnCompleteListener { showMain() }
    }

    private fun btn(text: String, onClick: () -> Unit) = Button(this).apply {
        this.text = text
        setOnClickListener { onClick() }
    }

    private fun txt(text: String) = TextView(this).apply {
        this.text = text
        textSize = 16f
    }

    // firebase key tidak boleh ada titik, jadi com.x.y disimpan sebagai com,x,y
    private fun keyOf(pkg: String) = pkg.trim().replace('.', ',')

    private fun showMain() {
        root.removeAllViews()
        code = prefs.getString("code", null) ?: (100000..999999).random().toString().also {
            prefs.edit().putString("code", it).apply()
            db.child("families/$it/created").setValue(System.currentTimeMillis())
        }

        root.addView(txt("Kode keluarga (isi di HP anak): $code"))

        val pkgIn = EditText(this).apply { hint = "package, contoh com.google.android.youtube" }
        val minIn = EditText(this).apply {
            hint = "batas menit per hari"
            inputType = InputType.TYPE_CLASS_NUMBER
        }
        root.addView(pkgIn)
        root.addView(minIn)

        root.addView(btn("Simpan batas harian") {
            val min = minIn.text.toString().toLongOrNull() ?: return@btn
            db.child("families/$code/limits/${keyOf(pkgIn.text.toString())}").setValue(min)
        })
        root.addView(btn("Blokir aplikasi") {
            db.child("families/$code/blocked/${keyOf(pkgIn.text.toString())}").setValue(true)
        })
        root.addView(btn("Buka blokir") {
            db.child("families/$code/blocked/${keyOf(pkgIn.text.toString())}").removeValue()
        })
        root.addView(btn("Kunci HP sekarang") { db.child("families/$code/lock").setValue(true) })
        root.addView(btn("Buka kunci HP") { db.child("families/$code/lock").setValue(false) })

        root.addView(txt("\nPemakaian hari ini:"))
        val usageView = txt("memuat...")
        root.addView(usageView)

        db.child("families/$code/usage").addValueEventListener(object : ValueEventListener {
            override fun onDataChange(s: DataSnapshot) {
                usageView.text = if (!s.hasChildren()) "belum ada data" else s.children.joinToString("\n") {
                    val menit = (it.getValue(Long::class.java) ?: 0L) / 60_000
                    "${it.key!!.replace(',', '.')}: $menit menit"
                }
            }
            override fun onCancelled(error: DatabaseError) {}
        })
    }
}

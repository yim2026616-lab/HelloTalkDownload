
import android.app.Activity
import android.os.Bundle
import android.content.Intent
import android.net.Uri
import android.widget.Toast

class MainActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        openHuaweiMarket()
    }

    private fun openHuaweiMarket() {
        val appId = "com.hellotalk"

        try {
            val intent = Intent(
                Intent.ACTION_VIEW,
                Uri.parse("market://details?id=$appId")
            )

            intent.setPackage("com.huawei.appmarket")
            startActivity(intent)

        } catch (e: Exception) {
            try {
                val webIntent = Intent(
                    Intent.ACTION_VIEW,
                    Uri.parse("https://appgallery.huawei.com/")
                )
                startActivity(webIntent)

                Toast.makeText(
                    this,
                    "请在华为应用市场搜索 HelloTalk",
                    Toast.LENGTH_LONG
                ).show()

            } catch (ex: Exception) {
                Toast.makeText(
                    this,
                    "无法打开华为应用市场",
                    Toast.LENGTH_LONG
                ).show()
            }
        }
    }
}

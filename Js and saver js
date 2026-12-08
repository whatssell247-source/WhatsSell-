const express = require('express');
const cors = require('cors');
const pool = require('./db');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

// Health check endpoint
app.get('/health', async (req, res) => {
  try {
    const result = await pool.query('SELECT NOW()');
    res.json({ status: 'ok', db_time: result.rows[0].now });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// 1. Register User
app.post('/api/users', async (req, res) => {
  const { email, password_hash, role = 'buyer' } = req.body;
  try {
    const { rows } = await pool.query(
      `INSERT INTO users (email, password_hash, role)
       VALUES ($1, $2, $3)
       RETURNING id, email, role, created_at`,
      [email, password_hash, role]
    );
    res.status(201).json(rows[0]);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// 2. Create Store
app.post('/api/stores', async (req, res) => {
  const { owner_id, store_name, slug, commission_rate = 10.0 } = req.body;
  try {
    const { rows } = await pool.query(
      `INSERT INTO stores (owner_id, store_name, slug, commission_rate)
       VALUES ($1, $2, $3, $4)
       RETURNING *`,
      [owner_id, store_name, slug, commission_rate]
    );
    res.status(201).json(rows[0]);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// 3. Create Product & Variant
app.post('/api/products', async (req, res) => {
  const {
    store_id,
    category_id = null,
    title,
    slug,
    description = '',
    base_price,
    sku,
    variant_name = 'Standard',
    stock_quantity = 10,
  } = req.body;

  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const productRes = await client.query(
      `INSERT INTO products (store_id, category_id, title, slug, description, base_price, is_published)
       VALUES ($1, $2, $3, $4, $5, $6, TRUE)
       RETURNING *`,
      [store_id, category_id, title, slug, description, base_price]
    );
    const product = productRes.rows[0];

    const variantRes = await client.query(
      `INSERT INTO product_variants (product_id, sku, variant_name, stock_quantity)
       VALUES ($1, $2, $3, $4)
       RETURNING *`,
      [product.id, sku, variant_name, stock_quantity]
    );
    await client.query('COMMIT');
    res.status(201).json({ product, variant: variantRes.rows[0] });
  } catch (err) {
    await client.query('ROLLBACK');
    res.status(400).json({ error: err.message });
  } finally {
    client.release();
  }
});

// 4. List Active Products
app.get('/api/products', async (req, res) => {
  try {
    const { rows } = await pool.query(
      `SELECT p.*, s.store_name, s.slug AS store_slug
       FROM products p
       JOIN stores s ON p.store_id = s.id
       WHERE p.is_published = TRUE AND s.is_active = TRUE
       ORDER BY p.created_at DESC`
    );
    res.json(rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// 5. Demo Order (Payment-Free)
app.post('/api/orders/demo', async (req, res) => {
  const { buyer_id, store_id, variant_id, unit_price, quantity } = req.body;
  const totalAmount = Number(unit_price) * Number(quantity);
  const demoPaymentRef = `demo_pi_${Date.now()}`;

  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const storeRes = await client.query(`SELECT commission_rate FROM stores WHERE id = $1`, [store_id]);
    if (storeRes.rows.length === 0) throw new Error('Store not found');

    const commissionRate = Number(storeRes.rows[0].commission_rate);
    const platformFee = Number(((totalAmount * commissionRate) / 100).toFixed(2));
    const vendorPayout = Number((totalAmount - platformFee).toFixed(2));

    const orderRes = await client.query(
      `INSERT INTO orders (buyer_id, payment_intent_id, total_amount, status)
       VALUES ($1, $2, $3, 'processing') RETURNING *`,
      [buyer_id, demoPaymentRef, totalAmount]
    );

    const vendorOrderRes = await client.query(
      `INSERT INTO vendor_orders (order_id, store_id, subtotal_amount, platform_fee_amount, vendor_payout_amount, payout_status)
       VALUES ($1, $2, $3, $4, $5, 'pending') RETURNING *`,
      [orderRes.rows[0].id, store_id, totalAmount, platformFee, vendorPayout]
    );

    const itemRes = await client.query(
      `INSERT INTO order_items (vendor_order_id, variant_id, unit_price, quantity)
       VALUES ($1, $2, $3, $4) RETURNING *`,
      [vendorOrderRes.rows[0].id, variant_id, unit_price, quantity]
    );

    await client.query('COMMIT');
    res.status(201).json({ order: orderRes.rows[0], vendor_order: vendorOrderRes.rows[0], item: itemRes.rows[0] });
  } catch (err) {
    await client.query('ROLLBACK');
    res.status(400).json({ error: err.message });
  } finally {
    client.release();
  }
});

// 6. Demo Subscription Route
app.post('/api/subscriptions/demo', async (req, res) => {
  const { user_id, store_id = null, plan_id } = req.body;
  try {
    const planRes = await pool.query(`SELECT * FROM subscription_plans WHERE id = $1 AND is_active = TRUE`, [plan_id]);
    if (planRes.rows.length === 0) return res.status(404).json({ error: 'Subscription plan not found' });

    const plan = planRes.rows[0];
    const now = new Date();
    const periodEnd = new Date(now);
    if (plan.billing_interval === 'yearly') {
      periodEnd.setFullYear(periodEnd.getFullYear() + 1);
    } else {
      periodEnd.setDate(periodEnd.getDate() + 30);
    }

    const demoRef = `demo_sub_${Date.now()}`;
    const { rows } = await pool.query(
      `INSERT INTO subscriptions (user_id, store_id, plan_id, status, external_subscription_ref, current_period_start, current_period_end)
       VALUES ($1, $2, $3, 'active', $4, $5, $6) RETURNING *`,
      [user_id, store_id, plan_id, demoRef, now.toISOString(), periodEnd.toISOString()]
    );
    res.status(201).json({ subscription: rows[0], plan });
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// 7. Marketing: Create Coupon
app.post('/api/marketing/coupons', async (req, res) => {
  const { store_id, code, discount_percent, min_order_amount = 0.0, max_uses = null, expires_at = null } = req.body;
  try {
    const { rows } = await pool.query(
      `INSERT INTO vendor_coupons (store_id, code, discount_percent, min_order_amount, max_uses, expires_at)
       VALUES ($1, UPPER($2), $3, $4, $5, $6) RETURNING *`,
      [store_id, code, discount_percent, min_order_amount, max_uses, expires_at]
    );
    res.status(201).json(rows[0]);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// 8. Marketing: Create Campaign
app.post('/api/marketing/campaigns', async (req, res) => {
  const { store_id, name, daily_budget, total_budget, cost_per_click, start_date, end_date = null, status = 'active' } = req.body;
  try {
    const { rows } = await pool.query(
      `INSERT INTO ad_campaigns (store_id, name, daily_budget, total_budget, cost_per_click, status, start_date, end_date)
       VALUES ($1, $2, $3, $4, $5, $6, $7, $8) RETURNING *`,
      [store_id, name, daily_budget, total_budget, cost_per_click, status, start_date, end_date]
    );
    res.status(201).json(rows[0]);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// 9. Marketing: Track Click
app.post('/api/marketing/clicks', async (req, res) => {
  const { campaign_id, product_id, buyer_id = null } = req.body;
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const campRes = await client.query(`SELECT * FROM ad_campaigns WHERE id = $1 FOR UPDATE`, [campaign_id]);
    if (campRes.rows.length === 0) throw new Error('Campaign not found');

    const campaign = campRes.rows[0];
    if (campaign.status !== 'active') throw new Error(`Campaign is not active`);

    const charge = Number(campaign.cost_per_click);
    const newSpent = Number((Number(campaign.spent_amount) + charge).toFixed(2));
    const nextStatus = newSpent >= Number(campaign.total_budget) ? 'depleted' : 'active';

    const clickRes = await client.query(
      `INSERT INTO ad_clicks (campaign_id, product_id, buyer_id, cpc_charged) VALUES ($1, $2, $3, $4) RETURNING *`,
      [campaign_id, product_id, buyer_id, charge]
    );
    const updatedCampRes = await client.query(
      `UPDATE ad_campaigns SET spent_amount = $1, status = $2 WHERE id = $3 RETURNING *`,
      [newSpent, nextStatus, campaign_id]
    );
    await client.query('COMMIT');
    res.status(201).json({ click: clickRes.rows[0], campaign: updatedCampRes.rows[0] });
  } catch (err) {
    await client.query('ROLLBACK');
    res.status(400).json({ error: err.message });
  } finally {
    client.release();
  }
});

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

-- ============================================================================
-- VitaMatch Database Schema v1.0
-- Privacy-First, Consent-Gated, Stage-Progressive Communication
-- ============================================================================

-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================================
-- 1. USERS TABLE (Core)
-- ============================================================================
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  encrypted_password_hash TEXT NOT NULL,
  email_verified BOOLEAN DEFAULT FALSE,
  phone_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE
);

-- ============================================================================
-- 2. CONSENT LOGS (Privacy-First)
-- ============================================================================
CREATE TABLE consent_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  consent_type VARCHAR(50) NOT NULL, -- 'gdpr', 'hipaa', 'image_analysis', 'health_sync'
  version VARCHAR(10) NOT NULL, -- Versioning for compliance
  agreed BOOLEAN NOT NULL,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP
);

-- ============================================================================
-- 3. PROFILES TABLE (Onboarding)
-- ============================================================================
CREATE TABLE profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  display_name VARCHAR(100) NOT NULL,
  bio TEXT,
  profile_photo_url TEXT,
  preferred_mode VARCHAR(20) NOT NULL DEFAULT 'manual', -- 'manual' or 'auto'
  blind_mode_enabled BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 4. HEALTH GOALS (Onboarding)
-- ============================================================================
CREATE TABLE health_goals (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  goal_text TEXT NOT NULL,
  category VARCHAR(50), -- 'fitness', 'nutrition', 'mental_health', 'sleep', 'stress'
  priority VARCHAR(10) DEFAULT 'medium', -- 'low', 'medium', 'high'
  is_public BOOLEAN DEFAULT FALSE, -- User consent to share with matches
  created_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 5. LIFESTYLE RHYTHMS (Onboarding)
-- ============================================================================
CREATE TABLE lifestyle_rhythms (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  sleep_schedule VARCHAR(20), -- 'early_bird', 'night_owl', 'flexible'
  gym_frequency VARCHAR(20), -- '1_per_week', '3_per_week', '5_per_week', 'never'
  activity_preference VARCHAR(50), -- 'outdoor', 'indoor', 'hybrid'
  dietary_preference VARCHAR(50), -- 'omnivore', 'vegetarian', 'vegan', 'pescatarian'
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 6. VALUES & BOUNDARIES (Onboarding)
-- ============================================================================
CREATE TABLE values_boundaries (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  smoking_tolerance VARCHAR(20), -- 'non_negotiable_no', 'prefer_no', 'ok'
  alcohol_tolerance VARCHAR(20),
  relationship_intent VARCHAR(50), -- 'marriage', 'long_term', 'flexible'
  communication_style VARCHAR(50), -- 'direct', 'gentle', 'detailed'
  dealbreakers TEXT, -- JSON array of dealbreaker strings (user-provided)
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 7. MATCHES TABLE (Core Relationship Tracking)
-- ============================================================================
CREATE TABLE matches (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_a_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  user_b_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  match_score NUMERIC(5, 2), -- 0.00 - 100.00
  match_reason TEXT, -- "Why matched" explanation for user
  current_stage INTEGER DEFAULT 1, -- 1-5
  user_a_accepted BOOLEAN DEFAULT FALSE,
  user_b_accepted BOOLEAN DEFAULT FALSE,
  user_a_rejected BOOLEAN DEFAULT FALSE,
  user_b_rejected BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  ended_at TIMESTAMP,
  UNIQUE(user_a_id, user_b_id)
);

-- ============================================================================
-- 8. STAGE PROGRESSION LOG (Audit Trail)
-- ============================================================================
CREATE TABLE stage_progression_log (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  match_id UUID NOT NULL REFERENCES matches(id) ON DELETE CASCADE,
  from_stage INTEGER NOT NULL,
  to_stage INTEGER NOT NULL,
  reason VARCHAR(100), -- 'auto_unlock', 'manual_unlock', 'user_request'
  triggered_by_user_id UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 9. MESSAGE THREADS (Communication)
-- ============================================================================
CREATE TABLE message_threads (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  match_id UUID NOT NULL UNIQUE REFERENCES matches(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 10. MESSAGES (Communication - Encrypted)
-- ============================================================================
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  thread_id UUID NOT NULL REFERENCES message_threads(id) ON DELETE CASCADE,
  sender_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  encrypted_content TEXT NOT NULL, -- Store encrypted message body
  message_type VARCHAR(20) DEFAULT 'text', -- 'text', 'voice_note', 'image'
  media_url TEXT, -- For voice notes, images
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 11. AI CONTEXT TAGS (For Activity/Lifestyle Analysis)
-- ============================================================================
CREATE TABLE ai_context_tags (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  photo_url TEXT,
  tag VARCHAR(50), -- 'hiking', 'yoga', 'cooking', 'running', etc.
  confidence NUMERIC(3, 2), -- 0.00-1.00 confidence score
  extracted_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 12. MATCH WEIGHTS (User Customization)
-- ============================================================================
CREATE TABLE match_weights (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  weight_sleep NUMERIC(3, 2) DEFAULT 0.20,
  weight_activity NUMERIC(3, 2) DEFAULT 0.25,
  weight_communication NUMERIC(3, 2) DEFAULT 0.25,
  weight_relationship_intent NUMERIC(3, 2) DEFAULT 0.20,
  weight_values NUMERIC(3, 2) DEFAULT 0.10,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 13. BIAS AUDIT LOG (Compliance)
-- ============================================================================
CREATE TABLE bias_audit_log (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  audit_date DATE NOT NULL DEFAULT CURRENT_DATE,
  total_matches_generated INTEGER,
  demographic_breakdown JSONB, -- { "gender": {...}, "age_range": {...} }
  bias_score NUMERIC(5, 2), -- 0.00-100.00, higher = more bias detected
  anomalies TEXT,
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 14. SAFETY CHECKLIST (Pre-Meet Verification)
-- ============================================================================
CREATE TABLE safety_checklists (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  match_id UUID NOT NULL REFERENCES matches(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  shared_location_with_friend BOOLEAN DEFAULT FALSE,
  told_friend_about_date BOOLEAN DEFAULT FALSE,
  meeting_in_public BOOLEAN DEFAULT FALSE,
  agreed_to_safety_practices BOOLEAN DEFAULT FALSE,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- ============================================================================
-- 15. UNMATCHES & BLOCKS (User Control)
-- ============================================================================
CREATE TABLE blocks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  blocker_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  blocked_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  reason VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(blocker_id, blocked_id)
);

-- ============================================================================
-- INDEXES (Performance)
-- ============================================================================
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_profiles_user_id ON profiles(user_id);
CREATE INDEX idx_consent_logs_user_id ON consent_logs(user_id);
CREATE INDEX idx_health_goals_user_id ON health_goals(user_id);
CREATE INDEX idx_matches_user_a ON matches(user_a_id);
CREATE INDEX idx_matches_user_b ON matches(user_b_id);
CREATE INDEX idx_messages_thread_id ON messages(thread_id);
CREATE INDEX idx_messages_sender_id ON messages(sender_id);
CREATE INDEX idx_stage_progression_match_id ON stage_progression_log(match_id);
CREATE INDEX idx_ai_context_tags_user_id ON ai_context_tags(user_id);
CREATE INDEX idx_blocks_blocker_id ON blocks(blocker_id);

-- ============================================================================
-- ROW-LEVEL SECURITY (Privacy Enforcement)
-- ============================================================================
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE health_goals ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE consent_logs ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own data
CREATE POLICY users_select_self ON users FOR SELECT USING (auth.uid() = id);
CREATE POLICY profiles_select_self ON profiles FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY health_goals_select_self ON health_goals FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY consent_logs_select_self ON consent_logs FOR SELECT USING (auth.uid() = user_id);

-- Policy: Messages visible only to participants
CREATE POLICY messages_select_participants ON messages FOR SELECT USING (
  auth.uid() = sender_id OR
  auth.uid() IN (
    SELECT user_a_id FROM matches WHERE matches.id = message_threads.match_id
    UNION
    SELECT user_b_id FROM matches WHERE matches.id = message_threads.match_id
  )
);

-- ============================================================================
-- AUDIT TRIGGERS (Data Integrity)
-- ============================================================================
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER users_update_timestamp
BEFORE UPDATE ON users FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER profiles_update_timestamp
BEFORE UPDATE ON profiles FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER lifestyle_rhythms_update_timestamp
BEFORE UPDATE ON lifestyle_rhythms FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER values_boundaries_update_timestamp
BEFORE UPDATE ON values_boundaries FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER matches_update_timestamp
BEFORE UPDATE ON matches FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER message_threads_update_timestamp
BEFORE UPDATE ON message_threads FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER match_weights_update_timestamp
BEFORE UPDATE ON match_weights FOR EACH ROW
EXECUTE FUNCTION update_timestamp();

-- ============================================================================
-- AUTO-DELETION POLICY (Data Minimization)
-- ============================================================================
-- Soft-delete users after 90 days of inactivity
-- Note: Implement as scheduled job/cron in application layer
-- DELETE FROM users WHERE deleted_at IS NOT NULL AND deleted_at < NOW() - INTERVAL '30 days';
